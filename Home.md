# Welcome to the DevTITANS 09 - HandsOn Final - Equipe 01 wiki!

## Hands-On Final da Equipe 01

Consiste na implementação de um **HAL de LoRa** para o Android (AOSP 14, produto `devtitans_lora`), indo do kernel (driver USB) até o aplicatvo. O sistema permite **enviar e receber mensagens via rádio LoRa** e **trocar a senha (key)** do dispositivo, passando por driver Linux, biblioteca C++, HAL AIDL, Manager Java e firmware ESP32.

---

## Estrutura do Repositório

## 1. Caso de uso

Dois nós LoRa trocam mensagens de texto: um é o **ESP32 ligado ao Android** (emulador, via USB) e o outro é um **segundo módulo ESP32/E32**. Pelo Android é possível **enviar mensagem**, acompanhar a **última mensagem recebida** e o **contador de mensagens**, e **trocar a senha (key)** do dispositivo.

| # | Cenário | Resultado esperado |
|---|---------|--------------------|
| 1 | Enviar mensagem pelo Android | ESP32 transmite pelo rádio; o outro nó recebe |
| 2 | Receber mensagem no Android | `rx_count` e `last_rx` atualizam |
| 3 | Trocar a senha | `GET_KEY` passa a devolver a senha nova |
| 4 | ESP32 desconectado | `connect()` = 0 (“Desconectado”) e o daemon não cai |

**Camadas do projeto**

| Camada | Pasta no repositório | Onde roda |
|--------|----------------------|-----------|
| Firmware | `caos/loraarduino.cpp` | ESP32 |
| Linux/driver | `caos/loracomm.c` + `kernel_recompilado/` | Kernel do Android |
| Bibliotecas | `device/devtitans/lora/loracomm_lib`, `loracomm_client` | Android (`/vendor`) |
| HAL / Binder / SELinux | `device/devtitans/lora/interfaces/lora`, `sepolicy` | Android (`/vendor`) |
| Service / Manager | `device/devtitans/lora/LoraManager` | Android (`system_ext`) |
| Application | `device/devtitans/lora/LoraApp` | Android (`system_ext`) |

### Preparação do ambiente

```bash
# 1) levar o device tree para o AOSP
cp -r <repo>/device/devtitans/lora ~/aosp/device/devtitans/

# 2) compilar
cd ~/aosp
source build/envsetup.sh
lunch devtitans_lora-eng
m

# 3) subir o emulador com o USB do CP2102 (ESP32)
emulator -qemu -device qemu-xhci,id=xhci -device usb-host,bus=xhci.0,vendorid=0x10c4,productid=0xea60 &
sleep 20
adb shell
```

> 📷 *Print:* `lunch devtitans_lora-eng` + saída final do `m` (build successful)

## 2. Firmware

**Arquivo:** `caos/loraarduino.cpp`

**Ligação do rádio E32 no ESP32**

| Sinal E32 | Pino ESP32 |
|-----------|------------|
| TX | 16 (`E32_RX_PIN`) |
| RX | 17 (`E32_TX_PIN`) |
| M0 | 18 (`E32_M0_PIN`) |
| M1 | 19 (`E32_M1_PIN`) |
| AUX | 21 (`E32_AUX_PIN`) |

Baud do rádio: **9600** · Baud da USB (CP2102): **115200** · Payload máximo: **200** bytes

**Comandos aceitos na USB (do driver para o ESP32)**

| Comando recebido | Resposta enviada |
|------------------|------------------|
| `SEND <texto>` | `RES SEND 1` (ok) / `RES SEND 0` (falha) |
| `PING` | `RES PING 1` / `RES PING 0` |
| `GET_AUX` | `RES GET_AUX 1` (RX) / `RES GET_AUX 0` (TX) |
| `GET_RX_COUNT` | `RES GET_RX_COUNT <n>` |
| `GET_LAST_RX` | `RES GET_LAST_RX <texto>` |
| `GET_KEY` | `RES GET_KEY <senha>` |
| `SET_KEY <senha>` | `RES SET_KEY 1` |
| `HELP` | lista dos comandos |

Quando uma mensagem chega pelo rádio, o firmware envia pela USB: `EVT RX <texto>`.

**Trecho da senha (GET_KEY / SET_KEY)**

```cpp
String key = "";          // chave/senha do LoRa (SET_KEY/GET_KEY)

if (cmd == "GET_KEY") {
  Serial.print("RES GET_KEY ");
  Serial.println(key);
  return;
}

if (cmd.startsWith("SET_KEY ")) {
  String newKey = cmd.substring(8);      // tudo depois de "SET_KEY "
  newKey.trim();
  key = newKey;
  Serial.println("RES SET_KEY 1");        // 1 = sucesso (convenção do driver)
  return;
}
```

> 📷 *Print:* `caos/loraarduino.cpp` (bloco dos comandos GET_KEY/SET_KEY)

**Gravar no ESP32 (Arduino IDE)**

1. Abrir `caos/loraarduino.cpp`;
2. Placa **ESP32 Dev Module** e selecionar a porta do CP2102;
3. Upload (`Ctrl+U`).

**Teste pelo monitor serial (115200 baud)**

```
SEND ola
GET_AUX
GET_RX_COUNT
GET_KEY
SET_KEY minhasenha
GET_KEY
```

> 📷 *Print:* monitor serial com `RES SEND 1` e `RES GET_KEY minhasenha`

---

## 3. Linux/driver

**Arquivos:** `caos/loracomm.c` (driver), `caos/Makefile`, `kernel_recompilado/loracomm.ko`, `kernel_recompilado/bzImage`

Driver USB para o chip serial **CP2102** (`10c4:ea60`) que conversa com o ESP32 e cria o diretório **`/sys/kernel/loracomm`**.

**Atributos criados em `/sys/kernel/loracomm`**

| Arquivo | Acesso | Comando enviado ao ESP32 |
|---------|--------|--------------------------|
| `send` | escrita | `SEND <valor>` |
| `ping` | leitura | `PING` |
| `aux` | leitura | `GET_AUX` |
| `rx_count` | leitura | `GET_RX_COUNT` |
| `last_rx` | leitura | `GET_LAST_RX` |
| `key` | leitura/escrita | `GET_KEY` / `SET_KEY <valor>` |

**`caos/Makefile`** (o `obj-m` aponta para o fonte do módulo — `loracomm.c`)

```make
obj-m += loracomm.o

KDIR := /lib/modules/$(shell uname -r)/build
PWD := $(shell pwd)

all:
	$(MAKE) -C $(KDIR) M=$(PWD) modules

clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean
```

> 📷 *Print:* `caos/loracomm.c` (início: `MODULE_*`, `id_table` com `VENDOR_ID 0x10C4` / `PRODUCT_ID 0xEA60`)

**Compilar o módulo**

```bash
cd <repo>/caos              # pasta caos do repositório (driver + firmware)
make
ls -lh loracomm.ko
modinfo loracomm.ko         # confira o vermagic
```

**Carregar no emulador** (o ESP32 precisa estar passado por USB no boot do emulador)

```bash
adb root
adb push kernel_recompilado/loracomm.ko /data/local/tmp/
adb shell insmod /data/local/tmp/loracomm.ko
adb shell dmesg | grep -i loracomm        # espera: "LoRaComm: === DISPOSITIVO CONECTADO ==="
adb shell ls /sys/kernel/loracomm         # aux key last_rx ping rx_count send
```

> 📷 *Print:* `adb shell ls /sys/kernel/loracomm` + `dmesg` com “DISPOSITIVO CONECTADO”

**Testar pelo sysfs**

```bash
adb shell cat /sys/kernel/loracomm/ping                        # 1
adb shell cat /sys/kernel/loracomm/aux                         # 1 = RX / 0 = TX
adb shell 'echo "ola lora" > /sys/kernel/loracomm/send'        # transmite pelo rádio
adb shell cat /sys/kernel/loracomm/rx_count                    # nº de mensagens recebidas
adb shell cat /sys/kernel/loracomm/last_rx                     # última mensagem recebida
adb shell 'echo minhasenha > /sys/kernel/loracomm/key'         # SET_KEY
adb shell cat /sys/kernel/loracomm/key                         # minhasenha (GET_KEY)
```

> 📷 *Print:* `cat /sys/kernel/loracomm/key` mostrando `minhasenha`

> **Nota:** o diretório `/sys/kernel/loracomm` só é criado quando o driver encontra o CP2102 (`usb_probe`). Se o `insmod` for feito antes do device aparecer na USB, rode `adb shell rmmod loracomm` e insira de novo.

---

## 4. Bibliotecas

**Arquivos:** `device/devtitans/lora/loracomm_lib/{loracomm_lib.h, loracomm_lib.cpp, Android.bp}` e `device/devtitans/lora/loracomm_client/{loracomm_client.cpp, loracomm_client.h, Android.bp}`

A biblioteca **`loracomm_lib`** acessa o dispositivo lendo/escrevendo os arquivos de `/sys/kernel/loracomm`. O **`loracomm_client`** é o cliente de linha de comando dessa biblioteca.

**Métodos da `loracomm_lib`**

| Método | Arquivo do sysfs | Retorno |
|--------|------------------|---------|
| `connect()` | `/sys/kernel/loracomm` | `1` conectado / `0` não encontrado |
| `send(payload)` | `send` (escrita) | `true`/`false` |
| `ping()` | `ping` | `true`/`false` |
| `getAux()` | `aux` | `true` = RX / `false` = TX |
| `getRxCount()` | `rx_count` | `long` |
| `getLastRx()` | `last_rx` | `string` |
| `getKey()` | `key` | `string` |
| `setKey(key)` | `key` (escrita) | `true`/`false` |

**Leitura/escrita do sysfs + conversão segura (sem exceções)**

```cpp
string Loracomm::readFileValue(string file) {
  if (this->connect() != 1) return "";               // sem dispositivo
  string value, filename = string("/sys/kernel/loracomm/") + file;
  ifstream file(filename);
  if (file.is_open()) { getline(file, value); file.close(); return value; }
  return "";
}

// strtol/strtoll: o Android compila código vendor com -fno-exceptions
static int  toInt (const string &v) { return v.empty() ? 0 : static_cast<int>(strtol(v.c_str(), nullptr, 10)); }
static long toLong(const string &v) { return v.empty() ? 0 : strtol(v.c_str(), nullptr, 10); }

bool Loracomm::ping()       { return toInt (this->readFileValue("ping")) != 0; }
bool Loracomm::getAux()     { return toInt (this->readFileValue("aux"))  != 0; }
long Loracomm::getRxCount() { return toLong(this->readFileValue("rx_count")); }
string Loracomm::getKey()   { return this->readFileValue("key"); }
bool Loracomm::setKey(string key) { return this->writeFileValue("key", key); }
```

> 📷 *Print:* `loracomm_lib.cpp` (métodos `ping`, `getAux`, `getRxCount`, `getKey`, `setKey`)

**`loracomm_lib/Android.bp`**

```
cc_library {
    name:        "loracomm_lib",
    srcs:        [ "*.cpp" ],
    export_include_dirs: [ "." ],
    installable: true,
    vendor:      true
}
```

**`loracomm_client/Android.bp`**

```
cc_binary {
    name:         "loracomm_client",
    srcs:         [ "loracomm_client.cpp" ],
    shared_libs:  [ "loracomm_lib" ],
    required:     [ "loracomm_lib" ],
    vendor: true,
}
```

**Compilar**

```bash
cd ~/aosp
m loracomm_lib
m loracomm_client
```

**Testar no device**

```bash
adb shell /vendor/bin/loracomm_client ping                # Ping enviado!
adb shell /vendor/bin/loracomm_client get-aux             # Dispositivo em modo de RX!
adb shell /vendor/bin/loracomm_client get-rx-count        # Quantidade de mensagens recebidas: N
adb shell /vendor/bin/loracomm_client get-last-rx         # Última mensagem: <texto>
adb shell /vendor/bin/loracomm_client send "ola lora"     # Mensagem enviada: ola lora
adb shell /vendor/bin/loracomm_client set-key minhasenha  # Key atualizada: minhasenha
adb shell /vendor/bin/loracomm_client get-key             # Key atual do dispositivo: minhasenha
```

> 📷 *Print:* `loracomm_client get-key` retornando `minhasenha`

---

## 5. HAL / Interface / Binder / SELinux

### 5.1 Interface AIDL

**Arquivos:** `interfaces/lora/devtitans/lora/ILora.aidl`, `interfaces/lora/Android.bp`, `interfaces/lora/aidl_api/devtitans.lora/current/`

`interfaces/lora/devtitans/lora/ILora.aidl`

```aidl
package devtitans.lora;

@VintfStability
interface ILora {
    int connect();
    boolean send(in String payload);
    boolean ping();
    int getAux();
    long getRxCount();
    String getLastRx();
    String getKey();
    boolean setKey(in String key);
}
```

**Transaction codes** (usados no `service call`): `1=connect`, `2=send`, `3=ping`, `4=getAux`, `5=getRxCount`, `6=getLastRx`, `7=getKey`, `8=setKey`.

`interfaces/lora/Android.bp`

```
aidl_interface {
    name:      "devtitans.lora",
    vendor:    true,
    srcs:      [ "devtitans/lora/*.aidl" ],
    stability: "vintf",
    owner:     "DevTITANS",
    backend: {
        cpp:  { enabled: true },
        java: { enabled: true, sdk_version: "module_current" },
        ndk:  { enabled: true },
    },
}
```

**Congelar a API** (cria/atualiza `aidl_api/devtitans.lora/current/`)

```bash
cd ~/aosp
m devtitans.lora-update-api
find device/devtitans/lora/interfaces/lora/aidl_api -type f
```

> 📷 *Print:* `ILora.aidl` e a saída do `m devtitans.lora-update-api`

### 5.2 Implementação dos métodos (`default/`)

**Arquivos:** `interfaces/lora/default/{lora_service.h, lora_service.cpp}`

```cpp
class LoraService : public BnLora {
    public:
        ndk::ScopedAStatus connect(int32_t* _aidl_return) override;
        ndk::ScopedAStatus send(const std::string& in_payload, bool* _aidl_return) override;
        ndk::ScopedAStatus ping(bool* _aidl_return) override;
        ndk::ScopedAStatus getAux(int32_t* _aidl_return) override;
        ndk::ScopedAStatus getRxCount(int64_t* _aidl_return) override;
        ndk::ScopedAStatus getLastRx(std::string* _aidl_return) override;
        ndk::ScopedAStatus getKey(std::string* _aidl_return) override;
        ndk::ScopedAStatus setKey(const std::string& in_key, bool* _aidl_return) override;
    private:
        Loracomm lora;                                 // Biblioteca
};
```

```cpp
ndk::ScopedAStatus LoraService::getKey(std::string* _aidl_return) {
    *_aidl_return = this->lora.getKey();
    LOG(INFO) << "getKey(): " << *_aidl_return;
    return ndk::ScopedAStatus::ok();
}

ndk::ScopedAStatus LoraService::setKey(const std::string& in_key, bool* _aidl_return) {
    *_aidl_return = this->lora.setKey(in_key);
    LOG(INFO) << "setKey(" << in_key << "): " << (*_aidl_return ? "true" : "false");
    return ndk::ScopedAStatus::ok();
}
```

> 📷 *Print:* `lora_service.h` e `lora_service.cpp`

### 5.3 Serviço binder, init e VINTF

**Arquivos:** `default/main.cpp`, `default/lora-default.rc`, `default/lora-default.xml`, `default/Android.bp`, `device_framework_matrix.xml`

```cpp
ABinderProcess_setThreadPoolMaxThreadCount(0);
shared_ptr<LoraService> lora_service = SharedRefBase::make<LoraService>();
const string instance = string() + ILora::descriptor + "/default";
binder_status_t status = AServiceManager_addService(lora_service->asBinder().get(), instance.c_str());
CHECK(status == STATUS_OK);
ABinderProcess_joinThreadPool();
```

`default/lora-default.rc`

```
service devtitans.lora-service /vendor/bin/hw/devtitans.lora-service
    interface aidl devtitans.lora.ILora/default
    class hal
    user root
    group root
```

`default/lora-default.xml` (o **módulo provê** o serviço)

```xml
<manifest version="1.0" type="device">
    <hal format="aidl">
        <name>devtitans.lora</name>
        <version>1</version>
        <fqname>ILora/default</fqname>
    </hal>
</manifest>
```

`device_framework_matrix.xml` (o **produto precisa** do serviço)

```xml
<compatibility-matrix version="1.0" type="framework">
    <hal format="aidl" optional="true">
        <name>devtitans.lora</name>
        <version>1</version>
        <interface>
            <name>ILora</name>
            <instance>default</instance>
        </interface>
    </hal>
</compatibility-matrix>
```

`default/Android.bp`

```
cc_binary {
    name:                  "devtitans.lora-service",
    relative_install_path: "hw",
    init_rc:               ["lora-default.rc"],
    vintf_fragments:       ["lora-default.xml"],
    vendor:                true,

    shared_libs: [
        "libbase",
        "libbinder_ndk",
        "loracomm_lib",
        "devtitans.lora-V1-ndk",
    ],

    srcs: [ "lora_service.cpp", "main.cpp" ],

    required: [ "loracomm_lib" ],
}
```

> 📷 *Print:* `main.cpp`, `lora-default.rc`, `lora-default.xml` e `Android.bp` do daemon

---

### 5.4 SELinux

**Arquivos:** `sepolicy/{lora.te, file_contexts, service_contexts, property_contexts}` e o `BoardConfig.mk`

`BoardConfig.mk`

```make
BOARD_VENDOR_SEPOLICY_DIRS += device/devtitans/lora/sepolicy
```

`sepolicy/file_contexts`

```
/vendor/bin/hw/devtitans.lora-service  u:object_r:lora_daemon_exec:s0
```

`sepolicy/service_contexts`

```
devtitans.lora.ILora/default  u:object_r:lora_service:s0
```

`sepolicy/property_contexts`

```
vendor.devtitans.lora.allow_simulated  u:object_r:vendor_lora_prop:s0
```

`sepolicy/lora.te`

```
type lora_service, service_manager_type;
type lora_daemon, domain;
type lora_daemon_exec, exec_type, vendor_file_type, file_type;

init_daemon_domain(lora_daemon);
vndbinder_use(lora_daemon);
allow lora_daemon servicemanager:binder { call transfer };
add_service(lora_daemon, lora_service)

allow lora_daemon sysfs:file { getattr open read write };

# apps privilegiados
allow platform_app lora_daemon:binder call;
allow platform_app lora_service:service_manager find;

# cliente de linha de comando (adb shell)
allow shell lora_service:service_manager find;
allow shell lora_daemon:binder call;
```

> 📷 *Print:* `sepolicy/lora.te` e os três arquivos de rótulos (`file_contexts`, `service_contexts`, `property_contexts`)

### 5.5 Produto e compilação

**Arquivo:** `device/devtitans/lora/devtitans_lora.mk`

```make
PRODUCT_PACKAGES += \
	devtitans.lora \
	devtitans.lora-service \
	loracomm_lib \
	loracomm_client \
	lora_service_client

DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE := device/devtitans/lora/device_framework_matrix.xml
```

```bash
cd ~/aosp
m devtitans.lora-service
```

### 5.6 Verificação

```bash
adb shell ps -ef | grep -v grep | grep lora-service          # daemon rodando
adb shell service list | grep ILora                          # devtitans.lora.ILora/default
adb shell ls -lhZ /vendor/bin/hw/devtitans.lora-service      # u:object_r:lora_daemon_exec:s0
adb shell ls -lh /vendor/lib/devtitans.lora-V1-*             # libs geradas pelo AIDL
adb shell cat /system/etc/vintf/compatibility_matrix.device.xml | grep -A3 -i lora
adb shell logcat -d | grep 'avc: denied' | grep -i lora      # deve sair vazio
```

**Métodos pelo `service call`**

```bash
adb shell service call devtitans.lora.ILora/default 1                  # connect
adb shell service call devtitans.lora.ILora/default 2 s16 "ola"        # send
adb shell service call devtitans.lora.ILora/default 3                  # ping
adb shell service call devtitans.lora.ILora/default 4                  # getAux
adb shell service call devtitans.lora.ILora/default 5                  # getRxCount
adb shell service call devtitans.lora.ILora/default 6                  # getLastRx
adb shell service call devtitans.lora.ILora/default 7                  # getKey
adb shell service call devtitans.lora.ILora/default 8 s16 "x"          # setKey
```

> 📷 *Print:* `ls -lhZ` do daemon e `service list | grep ILora`

**Cliente binder (`lora_service_client`)**

```bash
adb shell /vendor/bin/lora_service_client connect              # Dispositivo conectado!
adb shell /vendor/bin/lora_service_client ping                 # Ping enviado!
adb shell /vendor/bin/lora_service_client get-aux              # Dispositivo em modo de RX!
adb shell /vendor/bin/lora_service_client get-rx-count         # Quantidade de mensagens recebidas: N
adb shell /vendor/bin/lora_service_client get-last-rx          # Última mensagem: <texto>
adb shell /vendor/bin/lora_service_client send "ola lora"      # Mensagem enviada: ola lora
adb shell /vendor/bin/lora_service_client get-key              # Key atual do dispositivo: minhasenha
adb shell /vendor/bin/lora_service_client set-key novaSenha    # Key atualizada: novaSenha
```

> 📷 *Print:* `lora_service_client get-key` / `set-key`

---

## 6. Service / Manager

**Arquivos:** `device/devtitans/lora/LoraManager/{Android.bp, devtitans.loramanager.xml, src/devtitans/loramanager/LoraManager.java}`

O **Manager** é a biblioteca Java (JAR) que os apps usam para acessar o HAL — ela encapsula o acesso ao binder.

**`LoraManager.java`** (singleton)

```java
package devtitans.loramanager;

import android.util.Log;
import android.os.ServiceManager;
import android.os.IBinder;
import android.os.RemoteException;
import devtitans.lora.ILora;                          // Criado pelo AIDL

public class LoraManager {
    private static final String TAG = "DevTITANS.LoraManager";
    private IBinder binder;
    private ILora service;
    private static LoraManager instance;

    private LoraManager() {
        binder = ServiceManager.getService("devtitans.lora.ILora/default");
        if (binder != null) {
            service = ILora.Stub.asInterface(binder);
            ...
        }
    }

    public static LoraManager getInstance() {
        if (instance == null) instance = new LoraManager();
        return instance;
    }

    public int connect() throws RemoteException { return service.connect(); }
    public boolean send(String payload) throws RemoteException { return service.send(payload); }
    public boolean ping() throws RemoteException { return service.ping(); }
    public int getAux() throws RemoteException { return service.getAux(); }
    public long getRxCount() throws RemoteException { return service.getRxCount(); }
    public String getLastRx() throws RemoteException { return service.getLastRx(); }
    public String getKey() throws RemoteException { return service.getKey(); }
    public boolean setKey(String key) throws RemoteException { return service.setKey(key); }
}
```

> 📷 *Print:* `LoraManager.java`

**`LoraManager/Android.bp`**

```
java_library {
    name: "devtitans.loramanager",

    srcs: [ "src/**/*.java" ],

    static_libs: [ "devtitans.lora-V1-java" ],      // biblioteca gerada pelo AIDL
    required:    [ "devtitans.loramanager.xml" ],

    system_ext_specific: true,
    platform_apis:       true,
    installable:         true,
}

prebuilt_etc {
    name: "devtitans.loramanager.xml",
    src:  "devtitans.loramanager.xml",
    filename_from_src:     true,
    relative_install_path: "permissions",
    system_ext_specific:   true,
}
```

**`LoraManager/devtitans.loramanager.xml`**

```xml
<?xml version="1.0" encoding="utf-8"?>
<permissions>
    <library name="devtitans.loramanager" file="/system_ext/framework/devtitans.loramanager.jar"/>
</permissions>
```

**Produto** (`devtitans_lora.mk`)

```make
# Manager
PRODUCT_PACKAGES += devtitans.loramanager
```

**Compilar e verificar**

```bash
cd ~/aosp
m devtitans.loramanager

adb shell ls -lh /system_ext/framework/devtitans.loramanager.jar
adb shell ls -lh /system_ext/etc/permissions/devtitans.loramanager.xml
```

> 📷 *Print:* `ls -lh` do `devtitans.loramanager.jar` e do `.xml` de permissão

---

## 7. Application

**Arquivos:** `device/devtitans/lora/LoraApp/{Android.bp, app/src/main/AndroidManifest.xml, app/src/main/res/layout/activity_main.xml, app/src/main/res/values/strings.xml, app/src/main/java/devtitans/loraapp/MainActivity.java}`

App de teste **privilegiado** (vai para `system_ext`, usa `platform_apis` para acessar o `ServiceManager`). Faz as três operações: **enviar**, **receber** (polling de 1 s) e **trocar a senha**.

**`LoraApp/Android.bp`**

```
android_app {
    name: "LoraApp",

    srcs:          [ "app/src/**/*.java" ],
    resource_dirs: [ "app/src/main/res" ],
    static_libs:   [ "devtitans.lora-V1-java" ],

    system_ext_specific: true,
    platform_apis:       true,
    certificate:         "platform",
    use_embedded_native_libs: true,
    manifest: "app/src/main/AndroidManifest.xml",
}
```

**`app/src/main/AndroidManifest.xml`**

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="devtitans.loraapp">

    <application android:allowBackup="true" android:label="@string/app_name"
                 android:theme="@android:style/Theme.Material.Light">
        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

**`MainActivity.java`** (trechos)

```java
// acessa o HAL (via ServiceManager)
binder = ServiceManager.getService("devtitans.lora.ILora/default");
service = ILora.Stub.asInterface(binder);

// enviar
boolean ok = service.send(editMessage.getText().toString().trim());

// receber (polling de 1 s)
long count = service.getRxCount();
String last = service.getLastRx();

// trocar a senha
boolean okKey = service.setKey(editKey.getText().toString().trim());
textKey.setText(service.getKey());
```

**Produto** (`devtitans_lora.mk`)

```make
# App de teste do Lora
PRODUCT_PACKAGES += LoraApp
```

**Compilar, instalar e testar**

```bash
cd ~/aosp
m LoraApp
m
emulator -qemu &
adb shell ls -lh /system_ext/app/LoraApp/LoraApp.apk
adb shell ps -Z | grep loraapp          # u:r:platform_app:s0
```

No emulador, abrir o app **LoraApp**:

1. **Atualizar** → *Status:* “Conectado” (ESP32 na USB) ou “Desconectado”;
2. digitar a mensagem e **Enviar** → toast “Mensagem enviada!”;
3. **receber**: com o segundo nó LoRa transmitindo, “Mensagens recebidas” e “Última mensagem” atualizam sozinhos;
4. **Trocar senha** → digitar a nova senha e clicar em *Trocar senha* → toast “Senha alterada!”.

> 📷 *Print:* tela do `LoraApp` com “Conectado” + mensagem enviada
> 📷 *Print:* tela do `LoraApp` após receber mensagem (contador + última mensagem)
> 📷 *Print:* tela do `LoraApp` após trocar a senha (campo “Senha (key) atual”)
