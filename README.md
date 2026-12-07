# 🤖 Project JimBot

O **JimBot** é um robô móvel autônomo que detecta um alvo pela câmera e navega em direção a ele. No protótipo atual, o alvo utilizado é uma trena. O processamento de visão computacional roda em um Raspberry Pi 3, enquanto o controle dos motores é feito por uma placa controladora reaproveitada de AntMiner S9 (baseada no Zynq-7010), combinando geração de passos na FPGA, firmware *bare-metal* no processador ARM e dois drivers TB6560.

Projeto final desenvolvido para a disciplina de **Projeto de Sistemas Ubíquos e Embarcados**, do curso de Engenharia de Computação da UFSC.

![Bancada do JimBot: Raspberry Pi 3, placa AntMiner, fonte de 12 V e instrumentos](images/complete-setup.jpeg)

*Bancada: Raspberry Pi 3, controladora AntMiner, fonte de 12 V, cabo JTAG e instrumentos de medição.*

## O que ele faz

A navegação reage continuamente à posição do alvo na imagem: enquanto a trena permanece à frente, o robô avança; quando ela se aproxima o suficiente da câmera, ele para; caso o alvo saia do enquadramento, o robô gira na direção em que ele saiu até reencontrá-lo.

A cada quadro processado, o Raspberry Pi envia um comando de um caractere pela UART a 115200 baud:

- `r`: avançar (frente)
- `e`: girar à esquerda
- `d`: girar à direita
- `p`: parar

Ao receber esse caractere, a FPGA gera o trem de pulsos de 2 kHz nos conectores dos drivers para movimentar os motores.

## O que foi construído

- **Controle de motores em Zynq-7010:** reaproveitamento da placa de mineração com projeto de hardware no Vivado, lógica de geração de passos em Verilog, firmware *bare-metal* no Vitis e carga via JTAG.
- **Detector próprio:** filmagem e anotação manual da trena para treinar um modelo **NanoDet-Plus-m 320** de uma classe.
- **Execução embarcada:** inferência no Raspberry Pi 3 utilizando NCNN em `fp32`, operando a cerca de 3 quadros por segundo nos testes de bancada. O modo `int8` foi avaliado e descartado, pois reduziu a pontuação das detecções sem trazer ganho de velocidade que compensasse.

## Da câmera ao motor

![Pipeline da visão, da coleta do dataset até o comando na UART](images/vision-pipeline.png)

O fluxo de visão termina na emissão do caractere serial. A partir dali, o ARM da AntMiner escreve o comando e a FPGA aciona os dois motores. O diagrama de hardware completo, detalhando UART, AXI e os pinos J7/J8, está no [índice da documentação](doc/README.md).

![Terminal do Raspberry Pi 3 durante o rastreamento em fp32](images/result-vision.jpeg)

*Execução em fp32: o terminal mostra o ritmo da câmera e o rumo da trena.*

## 📂 Estrutura do Repositório

A documentação do projeto está dividida entre hardware, firmware e visão computacional. O índice com os detalhes de bancada, fiação e configurações do FPGA encontra-se em [doc/README.md](doc/README.md), enquanto as etapas de coleta, treino, quantização e execução no Pi estão em [vision/README.md](vision/README.md).

Para reproduzir o robô, siga esta ordem:

1. [Conectar a AntMiner e o Raspberry Pi 3](doc/conectando-placa-e-raspberry/README.md)
2. [Hardware FPGA e firmware bare-metal](doc/fpga-e-firmware/README.md)
3. [Controle dos motores e teste da UART](doc/controle-de-motores-e-teste-uart/README.md)
4. [Visão em tempo real](doc/pipeline-de-visao-computacional/README.md) (com detalhes do modelo em [vision/README.md](vision/README.md))
5. [Erros encontrados na bancada](doc/erros-e-solucoes/README.md)