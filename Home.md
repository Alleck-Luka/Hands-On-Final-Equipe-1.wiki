## Hands-On Final da Equipe 01

Consiste na implementação de um **HAL de LoRa** para o Android (AOSP 14, produto `devtitans_lora`), indo do kernel (driver USB) até o aplicatvo. O sistema permite **enviar e receber mensagens via rádio LoRa** e **trocar a senha (key)** do dispositivo, passando por driver Linux, biblioteca C++, HAL AIDL, Manager Java e firmware ESP32.

---

### A Equipe 01

- **Alberth Viana:** Programador Firmware (ESP32)
- **Alleck dos Santos:** Desenvolvedor AOSP
- **André França:** Desenvolvedor AOSP
- **Leandro Henrique:** Portar o Android
- **Luiz Pablo:** Portar o Android
- **Yago Campos:** Programador Firmware (ESP32)

---

## Recursos

- AOSP (Android 14) + emulador `x86_64` (produto `devtitans_lora-eng`);
- 2 kits ESP32 + rádio LoRa **E32** + chip USB **CP2102** (`10c4:ea60`);
- Motorola G100 com LineAge OS com AOSP (Android 14) modificado;
- OPCIONAL - Um segundo Motorola G100 com LineAge OS com AOSP (Android 14) modificado para validar a troca de mensagens;
- [Board Figma](https://www.figma.com/board/xq28UoX4sbdm6674I8hIIa/Hands-on-DevTITANS?node-id=0-1&t=7G43BBj8pZBM9fgl-1);
- [Apresentação - Parcial](https://docs.google.com/presentation/d/1XA-FbWcSzlT4mGFMXM8zReuM3Wv4x5qjV_vX4SVnap4/edit?slide=id.p2#slide=id.p2),

---

## Estrutura do Repositório

- [1. Caso de uso](https://github.com/Alleck-Luka/Hands-On-Final-Equipe-1/wiki/1.-Caso-de-uso)
- [2. Firmware](https://github.com/Alleck-Luka/Hands-On-Final-Equipe-1/wiki/2.-Firmware)
- [3. Linux/driver](https://github.com/Alleck-Luka/Hands-On-Final-Equipe-1/wiki/3.-Linux-driver)
- [4. Bibliotecas](https://github.com/Alleck-Luka/Hands-On-Final-Equipe-1/wiki/4.-Bibliotecas)
- [5. HAL / Interface / Binder / SELinux](https://github.com/Alleck-Luka/Hands-On-Final-Equipe-1/wiki/5.-HAL---Interface---Binder---SELinux)
- [6. Service / Manager](https://github.com/Alleck-Luka/Hands-On-Final-Equipe-1/wiki/6.-Service---Manager)
- [7. Application](https://github.com/Alleck-Luka/Hands-On-Final-Equipe-1/wiki/7.-Application)
