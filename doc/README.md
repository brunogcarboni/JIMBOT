# 🤖 Documentação do Projeto JimBot

Bem-vindo à documentação técnica do **JimBot** — um robô móvel autônomo de rastreamento visual de alvo (**trena**) construído sobre uma arquitetura heterogênea que combina um **Raspberry Pi 3** (visão computacional em tempo real) e uma placa controladora **AntMiner S9 (`XC7Z010_V1.0` — Xilinx Zynq-7010)** (controle determinístico dos motores de passo em hardware FPGA + firmware bare-metal ARM).

---

## 🏗️ Arquitetura Fim a Fim

```mermaid
flowchart LR
    CAM["Webcam USB"] --> RPI["Raspberry Pi 3\n(Visão Computacional — fp32)"]
    RPI -->|"UART (/dev/serial0 @ 115200)\nComandos: 'r', 'e', 'd', 'p'"| ARM["AntMiner Zynq PS\nARM Cortex-A9 (main.c)"]
    ARM -->|"AXI GPIO\n(0x41200000)"| FPGA["AntMiner Zynq PL\nFPGA (motor.v — 2 kHz)"]
    FPGA -->|"J7 / J8 (EN, CW, CLK)"| TB["2× Drivers TB6560"]
    TB --> MOT["2× Motores de Passo"]
```

---

## 🧰 Lista de Hardware (Bill of Materials)

- **Placa de Visão / Alto Nível:** Raspberry Pi 3 (Raspberry Pi OS 64-bit) + Webcam USB
- **Placa de Controle em Tempo Real:** Bitmain AntMiner ControlBoard `XC7Z010_V1.0` (SoC Xilinx Zynq-7010: Dual-Core ARM Cortex-A9 + FPGA Artix-7)
- **Programador JTAG:** Xilinx Platform Cable USB (conectado ao PC Ubuntu com Vivado/Vitis 2023.2)
- **Atuação:** 2× drivers de motor de passo **TB6560** + 2× motores de passo (NEMA 17 / 17HS4401)
- **Alimentação e Conexões:** Fonte **12 V** (AntMiner / drivers), fonte **5 V / 2.5 A+** (Raspberry Pi 3), jumpers fêmea-fêmea (ponte UART no conector **J12** e sinais de motor em **J7**/**J8**) e cabo Ethernet (para diagnóstico inicial)

![Bancada completa do JimBot: notebook, AntMiner, Raspberry Pi 3, fonte 12 V, osciloscópio e fonte de bancada](../images/complete-setup.jpeg)

*Bancada completa: Raspberry Pi 3, placa AntMiner, fonte de 12 V, cabo JTAG e instrumentos de medição.*

---

## 📚 Ordem de Leitura Recomendada

Siga os guias na ordem abaixo para compreender, configurar e reproduzir o projeto completo:

| Passo | Guia | O que aborda |
| :---: | :--- | :--- |
| **1** | [**Conectando a Placa AntMiner e o Raspberry Pi 3**](conectando-placa-e-raspberry/README.md) | Acesso SSH inicial (AntMiner e RPi 3), fiação física UART no conector **J12** e configuração da porta serial `/dev/serial0 -> ttyAMA0` no Raspberry Pi 3. |
| **2** | [**Hardware FPGA (Vivado) e Firmware Bare-Metal ARM (Vitis)**](fpga-e-firmware/README.md) | Pré-requisitos do Vivado/Vitis 2023.2, Block Design (`design_1.bd`), código Verilog (`motor.v`), pinout (`pins.xdc`), firmware C (`main.c`), script `run_jimbot.tcl` e protótipos anteriores. |
| **3** | [**Controle de Motores e Testes de Comunicação UART**](controle-de-motores-e-teste-uart/README.md) | Carregamento via `xsct run_jimbot.tcl`, mapeamento J7/J8 ↔ TB6560, protocolo ASCII (`r`, `e`, `d`, `p`), teste isolado via UART e verificação elétrica/AXI. |
| **4** | [**Pipeline de Visão Computacional em Tempo Real**](pipeline-de-visao-computacional/README.md) | Execução do `vision/run/main.py` em modo `fp32`, estados de rastreamento com o alvo (trena) e mapeamento de comandos no `commander.py`. *(Para treino e ambiente Python, veja também [vision/README.md](../vision/README.md)).* |
| **5** | [**Erros e Soluções (Troubleshooting)**](erros-e-solucoes/README.md) | Soluções para os problemas reais encontrados em bancada: clock da FPGA via XSCT, `/dev/serial0` ausente, glitch HDMI, erro `[pi5}` no `config.txt`, `hciuart`, `ModuleNotFoundError: cv2` e depuração UART/AXI. |

