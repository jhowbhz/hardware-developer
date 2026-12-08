# 📦 PandoraBox

Multiferramenta portátil de rádio e segurança construída sobre o firmware [**Bruce**](https://github.com/pr3y/Bruce) (AGPL‑3.0), rodando num kit **ESP32‑S3 2.8" touch (ES3C28P)** dentro de um case próprio impresso em 3D.

Uso **educacional** e para **testes de segurança autorizados em hardware que você mesmo possui**. Não use em redes, dispositivos ou sinais de terceiros sem permissão explícita — as leis locais valem.

> O firmware fica em [`pandora-box/`](./pandora-box/) (fork do Bruce, rebrandeado, focado só no ES3C28P). O case 3D e o restante do hardware são documentados aqui.

---

## 🧰 Hardware do projeto

| Módulo | Função | Habilita no firmware | Situação |
| --- | --- | --- | --- |
| Kit **ESP32‑S3 2.8" touch** (placa + bateria 3020 mAh + alto‑falante + cabos) | Cérebro, tela touch, áudio, Wi‑Fi, BLE, USB‑HID | WiFi, BLE, BadUSB, Áudio/Mic, LED RGB | ✅ |
| **microSD** | Armazenamento (scripts, capturas, dumps) | SD/LittleFS Mngr, logs, BadUSB payloads | ✅ |
| **RC522** + cartão/tag | NFC/RFID 13,56 MHz (lê e grava; **não emula** cartão) | RFID | ✅ |
| **Kit IR 38 kHz** (emissor + receptor) | Infravermelho | IR | ✅ |
| **CC1101** 433 MHz + antena SMA | Sub‑GHz (433/315/868/915 MHz) | RF | ✅ |
| **NRF24L01+ PA+LNA** + antena | 2,4 GHz | NRF24 | ✅ |
| **GPS NEO‑6M** + antena cerâmica | Localização, wardriving, hora | GPS / Wardriving | ✅ |
| **SIM800L** + antena mola | Celular **2G** (SMS/dados via AT) | Terminal UART / JS (sem menu GSM no Bruce) | ⚠️ em disputa de lugar |
| Módulo carregador c/ display (power bank) | Carga rápida USB‑C + 2× USB‑A + % | — (em paralelo à bateria) | ✅  |

> **Faltam peças pequenas:** chave deslizante 2 polos × 3 posições, 3 resistores 10k, 2 de 2k2, 1 capacitor 10 µF, 2 cabos JST 1,25 mm 4 vias e 6 parafusos M3×20.

---

## 🛠️ Tools

Cada ferramenta está marcada pela disponibilidade do **hardware** que ela precisa (mesma legenda acima). As de Wi‑Fi, BLE e BadUSB já funcionam hoje; as de rádio dependem dos módulos que estão chegando/a confirmar.

### 📶 Wi‑Fi `✅` (nativo do ESP32‑S3)

**Defensivo**
- [x] Conectar a Wi‑Fi / subir Access Point próprio
- [x] Scan de redes e de hosts (com port scan TCP)
- [x] RAW Sniffer — observar tráfego 802.11 e capturar handshakes
- [x] Wardriving (com GPS) + upload para **WiGLE**
- [x] WireGuard (túnel VPN)
- [x] TelNet / SSH / TCP client / TCP listener (administração e diagnóstico)
- [x] Brucegotchi — acompanhar/“fazer amizade” com Pwnagotchi (passivo)

**Ofensivo** *(testes autorizados)*
- [x] Deauth em alvo · Deauth Flood (vários alvos)
- [x] Beacon Spam (floodar SSIDs falsos)
- [x] Evil Portal (captive portal) · Evil Portal + Deauth
- [x] ARP Spoofing · ARP Poisoning
- [x] Responder (LLMNR/NBT‑NS)
- [x] Brucegotchi — pwngrid spam (faces/nomes), flood de peers

### 🔵 BLE `✅` (nativo)

**Defensivo**
- [x] BLE Scan — descobrir e listar dispositivos próximos

**Ofensivo**
- [x] Bad BLE — rodar scripts Ducky por Bluetooth
- [x] Advertisement Spam: iOS · Windows · Samsung · Android · Spam All
- [ ] BLE Keyboard — só Cardputer/T‑Deck (não no ES3C28P)

### 🔌 BadUSB / HID `✅` (USB nativo, `USB_as_HID`)

**Ofensivo**
- [x] BadUSB — payloads Ducky a partir da LittleFS **e** do microSD
- [ ] USB Keyboard interativo — só Cardputer/T‑Deck

### 📡 RF Sub‑GHz `✅` 

**Defensivo**
- [x] Scan / Copy de sinais · leitura de RAW data
- [x] Spectrum (ver atividade na banda)
- [x] Decode/Encode de protocolos

**Ofensivo**
- [x] Custom SubGhz / Replay (estilo Flipper)
- [x] Jammer Full (onda quadrada contínua) · Jammer Intermitente (PWM)
- [ ] Rolljam (no roteiro da 2.0)

### 🛰️ NRF24 2,4 GHz `✅` (NRF24L01+)

**Defensivo**
- [x] 2.4G Spectrum — analisar canais 2,4 GHz

**Ofensivo**
- [x] NRF24 Jammer
- [ ] Mousejack / keyboard jacking (roteiro da 2.0)

### 💳 RFID / NFC `✅` (**RC522**, 13,56 MHz)

**Defensivo**
- [x] Ler tag · ler 125 kHz · File Info · salvar/carregar arquivo

**Ofensivo**
- [x] Clonar tag · escrever dados · escrever registros NDEF · apagar dados
- [x] Amiibolink · Chameleon
- [ ] Emular tag — o RC522 **não emula**; precisaria de um PN532

### 🔦 Infravermelho (IR) `✅` (kit 38 kHz)

**Defensivo**
- [x] IR Receiver — capturar comandos de controles

**Ofensivo**
- [x] TV‑B‑Gone (desligar TVs)
- [x] Custom IR / Replay (NEC, NECext, SIRC, SIRC15/20, Samsung32, RC5, RC5X, RC6)

### 📍 GPS `✅` (NEO‑6M) — coleta

- [x] Localização e hora (sync de relógio)
- [x] Wardriving (alimenta o Wi‑Fi scan) + WiGLE

### 📱 Celular 2G `⚠️` (precisa do **SIM800L**) — experimental

- [ ] SMS e dados via comandos **AT** (terminal UART / JS). O Bruce não tem menu de GSM; a UART da placa já é disputada por GPS/rádios, então exige uma chave extra e alimentação direta da bateria. Além disso, o 2G no Brasil tende a sair do ar até ~2028.

### 🔧 Wire Tools `✅` (bancada: jumpers/protoboard) — diagnóstico

- [x] UART Terminal (baudrate presets + custom, RX/TX configuráveis)
- [x] I2C Bus — scan (0x08–0x77), leitura/escrita de registradores, dump de 256 bytes
- [x] SPI Bus — detecção JEDEC de flash, console HEX
- [x] JTAG Scanner — leitura de IDCODE (bit‑bang TCK/TMS/TDI/TDO)
- [x] Multímetro — continuidade pino↔pino e pino→GND, com bipe

### 🧩 Outros `✅` (nativos / microSD)

- [x] Interpretador **JavaScript** (acesso a I2C e, no roteiro, SPI/UART)
- [x] WebUI (gerenciar SD/SPIFFS pelo navegador)
- [x] Gerenciador de SD Card e LittleFS (ver imagem, tocar áudio, ver arquivos)
- [x] QRCodes — custom e **PIX**
- [x] Mic Spectrum · LED RGB · iButton · Megalodon
- [x] Connect (ESPNOW) — enviar/receber arquivos e comandos entre placas
- [x] Relógio — RTC, ajuste por NTP, ajuste manual
- [ ] FM — depende de módulo de rádio FM (não está no hardware atual)

---

## 🏗️ Build e flash

O firmware tem seu próprio README em [`pandora-box/`](./pandora-box/README.md). Resumo:

```sh
# a partir de pandora-box/
pio run -e ES3C28P            # build
pio run -e ES3C28P -t upload  # build + grava via USB
```

A placa aparece como porta serial USB (`COM3` no Windows). Se o upload não achar, passe `--upload-port <porta>`.

---

## 📜 Licença e créditos

O firmware é um fork do [**Bruce**](https://github.com/pr3y/Bruce) e mantém a licença **AGPL‑3.0**. Todo o crédito do firmware vai para os autores e a comunidade do Bruce; a lista completa de funções está na [Bruce Wiki](https://wiki.bruce.computer/). Veja [`pandora-box/THIRD_PARTY.md`](./pandora-box/THIRD_PARTY.md) para as atribuições de terceiros.
