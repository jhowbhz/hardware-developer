# 🔀 Fiação — chave deslizante dos rádios SPI (RC522 · CC1101 · NRF24)

Como ligar os **3 módulos de rádio SPI** do PandoraBox numa chave deslizante
**2 polos × 3 posições (2P3T)**, usando os **4 únicos GPIOs livres** do header de
expansão do ES3C28P. Mantém a pinagem que o firmware (fork do Bruce) **já espera**
— portanto **não exige mexer em código**.

> ⚠️ **Isto é um mod físico.** O desenho bate com a config commitada em
> `pandora-box/boards/ES3C28P/interface.cpp` e com a [[pinagem oficial]](../README.md),
> mas **teste na bancada antes de confiar 100%** (ver checklist no fim). O ponto
> delicado é o nó do CC1101 (SO + GDO0 no mesmo pino) — é o que o Bruce usa em
> placas apertadas, funciona, mas merece confirmação.

---

## Mapa de pinos (os 4 livres do header 1.25mm)

| GPIO | Função SPI | Observação |
| --- | --- | --- |
| **14** | SCK (clock) | fixo, vai nos 3 módulos em paralelo |
| **3**  | MOSI (dados p/ módulo) | fixo; **também** é o `CE` do NRF24 (firmware `ce=3`) |
| **2**  | MISO (dados do módulo) | **comutado** pelo switch; é também o `GDO0` do CC1101 (firmware `gdo0=2`) |
| **21** | CS (chip select) | **comutado** pelo switch |

Os três módulos colocam o MISO/SO em **alta‑impedância** quando o CS está
desligado — por isso o SCK e o MOSI podem ficar ligados em paralelo sem brigar.
O 2º polo isola o nó do MISO só no módulo ativo, o que evita qualquer contenção
e mantém o `GDO0` do CC1101 longe dos outros quando eles estão ativos.

---

## A chave 2P3T

```
                       ┌──────────────── POLO 1 (CS) ──────────────┐
   ESP32 GPIO21 ───────┤ comum                                     │
                       │   pos.1 ──► RC522  CS/SDA                  │
                       │   pos.2 ──► CC1101 CSN                     │
                       │   pos.3 ──► NRF24  CSN                     │
                       └───────────────────────────────────────────┘

                       ┌──────────── POLO 2 (MISO / readback) ─────┐
   ESP32 GPIO2  ───────┤ comum                                     │
                       │   pos.1 ──► RC522  MISO (SO)              │
                       │   pos.2 ──► CC1101 SO  +  GDO0  (ver nota) │
                       │   pos.3 ──► NRF24  MISO (SO)              │
                       └───────────────────────────────────────────┘

   As duas posições de um polo andam JUNTAS: posição física da chave
   = módulo ativo (1=RC522, 2=CC1101, 3=NRF24).
```

---

## Ligações FIXAS (sem passar pela chave)

Ligar em **paralelo nos três módulos**:

| Sinal ESP32 | Vai em | Módulos |
| --- | --- | --- |
| GPIO14 (SCK) | SCK / SCK / SCK | RC522 · CC1101 · NRF24 |
| GPIO3 (MOSI) | MOSI / SI / MOSI | RC522 · CC1101 · NRF24 |
| **GPIO3 também** | — / — / **CE** | NRF24 (firmware `ce=3`) |
| **3V3** | VCC / VCC / VCC | os três (ver cap abaixo) |
| **GND** | GND / GND / GND | os três |

Linhas de controle que vão em **nível fixo** (não precisam de pino):

| Módulo | Pino | Liga em |
| --- | --- | --- |
| RC522 | RST | 3V3 |

### Alimentação / decoupling
- O **NRF24L01+ PA/LNA** é faminto em pico de corrente e sujo de ruído → solde o
  **capacitor de 10 µF** (o que está na sua lista de faltantes) **direto entre
  VCC e GND do NRF24**, o mais perto possível do módulo. Sem isso ele reinicia /
  trava em TX.
- RC522 e CC1101 são de boa no 3V3 da placa.

---

## Nota sobre o nó do CC1101 (posição 2 do Polo 2)

O firmware define `gdo0=2` e `miso=2` — ou seja, o ESP32 usa **o mesmo GPIO2**
para ler o SPI (SO) **e** para capturar o stream bruto de RX (GDO0) do CC1101.

Na prática, no CC1101 você liga **SO e GDO0 no mesmo fio** que vai pra posição 2
do Polo 2. É assim que o Bruce opera em placas sem pino sobrando:
- **Config** do rádio: via SPI (usa SO).
- **Captura RX** (Scan/Copy/Spectrum/Decode): lê o GDO0 como entrada digital.

Como só o CC1101 fica selecionado nessa posição, não há briga com RC522/NRF24.
A ressalva é interna ao CC1101 (dois outputs no mesmo nó) — por isso o
**bench‑test do RX** é obrigatório antes de dar como pronto.

---

## ✅ Checklist de bancada (antes de soldar definitivo)

Monte primeiro em **protoboard/jumper**, não solde direto:

1. **Continuidade**: cada posição da chave fecha no módulo certo (multímetro).
2. **Só um CS por vez**: nas 3 posições, confirme que apenas 1 módulo recebe CS.
3. **RC522 (pos.1)**: menu RFID → ler uma tag conhecida. ✅ se lê.
4. **CC1101 (pos.2)**:
   - TX: Custom SubGhz / Replay dispara. ✅
   - **RX: Scan/Copy captura um sinal real** (controle de portão/carro seu). ⬅️ o teste que importa
5. **NRF24 (pos.3)**: 2.4G Spectrum mostra atividade; Jammer liga. ✅
6. **Trocar de posição com a placa ligada** não deve travar nem resetar. Se
   resetar, provavelmente falta o cap de 10 µF no NRF24 ou glitch de CS — adicione
   pull‑up de 10k no CS (você tem 10k na lista).

---

## Limites conhecidos deste mod

- **Um rádio SPI por vez** (é o trade da chave; o Bruce já usa um módulo de cada
  vez, então no uso normal não incomoda).
- **PN532** (se usar) fica no barramento **I2C** (15/16), fora da chave.
- Se um dia quiser **dois rádios vivos ao mesmo tempo**, aí sim entra um
  **MCP23017** (expansor I2C) pra dar CS/controle dedicados — custa patch na HAL.

---

*Referência cruzada: [`README.md`](../README.md) (hardware + pinagem) ·
`pandora-box/boards/ES3C28P/interface.cpp` (pinos no firmware).*
