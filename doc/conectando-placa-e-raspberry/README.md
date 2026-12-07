# 🔌 Conectando a Placa AntMiner e o Raspberry Pi 3

## 📑 Sumário

- [Acessando o SSH da Placa AntMiner e do Raspberry Pi 3](#-acessando-o-ssh-da-placa-antminer-e-do-raspberry-pi-3)
  - [SSH do Antminer](#ssh-do-antminer)
  - [SSH do Raspberry Pi](#ssh-do-raspberry-pi)
- [Comunicação entre a Placa de Controle Antminer e o Raspberry Pi 3](#-comunicação-entre-a-placa-de-controle-antminer-e-o-raspberry-pi-3)
  - [Configurando a conexão física](#configurando-a-conexão-física-com-ambas-as-placas-desligadas)
  - [Fazendo algumas configurações](#fazendo-algumas-configurações)

---

## 🖥️ Acessando o SSH da Placa AntMiner e do Raspberry Pi 3

A abordagem que adotamos foi conectar a placa AntMiner diretamente à entrada de cabo Ethernet do PC enquanto ele está configurado para compartilhar sua conexão com qualquer dispositivo cabeado. Se você não sabe como fazer isso, siga as instruções abaixo; caso contrário, pode pulá-las.

1. Acesse o aplicativo `Configurações` no Ubuntu e clique em `Rede`.
2. Clique no ícone de engrenagem para acessar as `Configurações de Rede`.
3. Lá, na aba `IPv4`, selecione `Compartilhado com outros computadores` e clique em `Aplicar`.

O Raspberry Pi foi conectado ao mesmo Wi-Fi em que o PC está conectado.

> [!IMPORTANT]
> Por favor, use Linux.

> [!NOTE]
> **Quando o SSH na AntMiner é necessário:** O acesso SSH via Ethernet à AntMiner é utilizado para verificação inicial de saúde da placa e diagnósticos sobre o sistema operacional de fábrica da Bitmain (Angstrom Linux). Na operação final do robô, o controle dos motores roda em **bare-metal via JTAG** (`xsct run_jimbot.tcl`), reiniciando o ARM e substituindo o sistema da Bitmain — dispensando o cabo Ethernet na AntMiner durante a execução (veja [Hardware FPGA e Firmware](../fpga-e-firmware/README.md)).

### SSH do Antminer

**1.** Instale a ferramenta de mapeamento de rede `nmap` executando:

```bash
sudo apt install nmap
```

**2.** Após a instalação, execute o seguinte comando:

```bash
ip -4 route | grep 'proto kernel'
```

**3.** Procure o IP DHCP criado pelo Linux (geralmente `10.42.0.X/X`) e então execute:

```bash
sudo nmap -sn 10.42.0.X/X
```

> [!TIP]
> Substitua `X/X` pelo IP e intervalo correspondentes que você encontrou. Se você não adotou a mesma abordagem que nós e conectou a placa a um roteador, o IP e o intervalo geralmente são `192.168.X.X/XX`.

**4.** Encontre o dispositivo correto e seu IP, e acesse o SSH executando:

```bash
ssh -o KexAlgorithms=+diffie-hellman-group14-sha1 -o HostKeyAlgorithms=+ssh-rsa root@10.42.0.X
```

> [!NOTE]
> Devido ao sistema operacional mais antigo da Bitmain na placa, o Linux tem alguma dificuldade para se conectar a ela. As flags `+diffie-hellman-group14-sha1` e `+ssh-rsa` são necessárias para a conexão SSH.

**5.** Após acessar o SSH, ele fará uma pergunta e aguardará uma entrada; digite `yes`.
Depois de digitar, a linha de comando pedirá uma senha. A senha padrão do firmware de fábrica da Bitmain geralmente é `admin`; se não funcionar, tente digitar `root`.

Se tudo der certo, você deverá ver o seguinte texto no seu terminal.

```console
root@antMiner:~#
```

### SSH do Raspberry Pi

Caso o Raspberry Pi esteja na mesma rede Wi-Fi do seu computador Ubuntu, você pode acessá-lo diretamente pelo hostname mDNS:

```bash
ssh jimbot@jimbot.local
```

Caso `jimbot.local` não resolva na rede, utilize uma das alternativas abaixo para descobrir o endereço IP do Raspberry Pi:

#### Opção A — Varredura da sub-rede Wi-Fi/Roteador com `nmap`

1. Verifique a sua sub-rede atual no PC Ubuntu com `ip -4 addr`.
2. Faça a varredura da sub-rede com o `nmap` (substituindo `192.168.4.0/24` pela sua sub-rede real):

```bash
sudo nmap -sn 192.168.4.0/24
```

3. Procure pelo dispositivo cujo fabricante MAC seja **Raspberry Pi** e conecte-se via SSH usando o IP encontrado:

```bash
ssh jimbot@<ENDERECO_IP>
```

#### Opção B — Cabo Ethernet direto no PC Ubuntu

1. Conecte um cabo Ethernet diretamente entre o notebook Ubuntu e o Raspberry Pi utilizando o mesmo perfil Ethernet **"Compartilhado com outros computadores"** configurado anteriormente para a AntMiner.
2. Descubra o endereço `10.42.0.x` atribuído ao Raspberry Pi executando:

```bash
ip neigh | grep 10.42.0
```

3. Acesse o terminal via SSH:

```bash
ssh jimbot@10.42.0.<X>
```

---

## 🔗 Comunicação entre a Placa de Controle Antminer e o Raspberry Pi 3

### Configurando a conexão física (Com Ambas as Placas Desligadas)

Se você olhar de perto para a Placa de Controle Antminer, poderá ver três pinos próximos aos jumpers de configuração de boot, ao slot de cartão microSD e ao módulo Ethernet. O conector é identificado como **J12** e os pinos são **GND**, **TXD** (TX) e **RXD** (RX).

![Placa AntMiner com os três jumpers no conector J12 e os fios dos conectores de motor](../../images/connections-miner.jpeg)

*AntMiner com os três jumpers no conector **J12** (UART). Os fios coloridos nos headers superiores são os sinais de motor em **J7**/**J8**, detalhados no guia de controle de motores.*

#### Conectando os fios ao Raspberry Pi 3

Utilize três jumpers fêmea-fêmea entre a barra de 40 pinos GPIO do Raspberry Pi 3 e o conector UART de 3 pinos da AntMiner (em ligação cruzada `TX -> RX` e `RX -> TX`):

| Antminer (J12) |     | Sinal no Pi | Raspberry Pi           | Pino físico |
| :------------: | :-: | :---------: | :--------------------- | :---------: |
| `GND`          | ➜   | `GND`       | `GND`                  | 6 (ou 9)    |
| `RX` (`RXD`)   | ➜   | `TXD`       | `GPIO14` (UART TX)     | 8           |
| `TX` (`TXD`)   | ➜   | `RXD`       | `GPIO15` (UART RX)     | 10          |

![Raspberry Pi 3 com jumpers UART no header GPIO, alimentação, HDMI e USB](../../images/connections-rasp.jpeg)

*Jumpers UART no GPIO do Raspberry Pi 3 (pinos 6, 8 e 10), com alimentação, HDMI e USB conectados.*

> [!CAUTION]
> Verifique se cada jumper está bem firme, confirme que `TX` está ligado ao `RX` (cruzado) e garanta que **nenhum fio encoste nos pinos físicos 2 ou 4 do Raspberry Pi (5V)**, pois os pinos lógicos operam em 3.3V.

### Fazendo algumas configurações

#### Habilitando a Porta Serial no Raspberry Pi 3

Digite `sudo raspi-config` no terminal e siga as instruções:

1. Vá em `Interface Options`
2. Selecione `Serial Port`
3. Responda às perguntas da seguinte forma:
   - *Would you like a login shell to be accessible over serial?* ➜ **No** (Desabilita o shell de login via serial)
   - *Would you like the serial port hardware to be enabled?* ➜ **Yes** (Habilita a interface serial de hardware)
4. Selecione **Finish** (você pode reiniciar após concluir o próximo passo).

#### Problema de Desvio de Clock UART (Roteando `ttyAMA0` e Desabilitando o Bluetooth)

> [!WARNING]
> Como a taxa de transmissão (baud rate) da mini-UART padrão (`ttyS0`) flutua com as mudanças de clock da CPU (causando erros de enquadramento e corrupção de dados), é obrigatório desabilitar o Bluetooth para liberar a UART de hardware dedicada (`ttyAMA0`) nos pinos GPIO 14/15.

1. Acesse o arquivo de configuração de boot do Pi executando `sudo nano /boot/firmware/config.txt` (no Raspberry Pi OS Bookworm/Trixie) ou `sudo nano /boot/config.txt` (em versões mais antigas).
2. Vá até o final do arquivo e certifique-se de que as duas diretivas abaixo estejam posicionadas diretamente sob a seção **`[all]`** (e não sob seções específicas como `[pi4]`, `[cm4]` ou `[pi5]`):

```ini
[all]
enable_uart=1
dtoverlay=disable-bt
```

3. Verifique se o console serial de login não permaneceu ativo na linha de comando de boot do kernel:

```bash
cat /boot/firmware/cmdline.txt
```

> [!NOTE]
> A saída **não** deve conter `console=serial0,115200` nem `console=ttyAMA0,115200`. Caso contenha, edite `/boot/firmware/cmdline.txt` e remova apenas esse parâmetro `console=...`, mantendo todos os demais parâmetros em uma única linha.

4. Caso esteja em uma versão antiga do sistema operacional, desabilite o serviço serial do Bluetooth:

```bash
sudo systemctl disable hciuart
```

*(No Raspberry Pi OS Bookworm/Trixie, a mensagem `"Unit hciuart.service does not exist"` é normal e pode ser ignorada, pois o `dtoverlay=disable-bt` já desativa o Bluetooth antes do kernel iniciar).*

5. Para verificar se tudo deu certo após reiniciar (`sudo reboot`), execute:

```bash
ls -l /dev/serial0
```

A saída deve mostrar `/dev/serial0` apontando para `ttyAMA0` (e **não** para `ttyS0`):

```console
lrwxrwxrwx 1 root root 5 Oct 29 01:46 /dev/serial0 -> ttyAMA0
```

#### Concedendo acesso permanente de leitura/escrita à interface serial

Adicione o seu usuário ao grupo `dialout` e reinicie para aplicar as permissões:

```bash
sudo usermod -a -G dialout $USER
sudo reboot
```

Para confirmar que a permissão está ativa, execute `groups` após o login e verifique se `dialout` aparece na listagem.

> [!NOTE]
> Este comando é necessário para que scripts como o `commander.py` possam abrir `/dev/serial0` sem `sudo`, evitando erros do tipo **Permission denied**.

---

[🏠 Índice da Documentação](../README.md) | [Próximo: Hardware FPGA (Vivado) e Firmware Bare-Metal ARM (Vitis) ➡️](../fpga-e-firmware/README.md)
