# 🔌 Conectando a Placa AntMiner e o Raspberry Pi 3

## 📑 Sumário

- [Acessando o SSH da Placa AntMiner e do Raspberry Pi 3](#-acessando-o-ssh-da-placa-antminer-e-do-raspberry-pi-3)
  - [SSH do Antminer](#ssh-do-antminer)
  - [SSH do Raspberry Pi](#ssh-do-raspberry-pi)
- [Comunicação entre a Placa de Controle Antminer e o Raspberry Pi 3](#-comunicação-entre-a-placa-de-controle-antminer-e-o-raspberry-pi-3)
  - [Configurando a conexão física](#configurando-a-conexão-física)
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

### SSH do Antminer

**1.** Instale a ferramenta de mapeamento de rede `nmap` executando:

```bash
sudo apt install nmap
```

**2.** Após a instalação, execute o seguinte comando:

```bash
ip -4 route | grep 'proto kernel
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

---

## 🔗 Comunicação entre a Placa de Controle Antminer e o Raspberry Pi 3

### Configurando a conexão física

Se você olhar de perto para a Placa de Controle Antminer, poderá ver três pinos próximos aos jumpers de configuração de boot, ao slot de cartão microSD e ao módulo Ethernet. O conector é identificado como **J12** e os pinos são **GND**, **TXD** e **RXD**.

#### Conectando os fios ao Raspberry Pi 3

| Antminer (J12) |     | Raspberry Pi           | Pino físico |
| :------------: | :-: | :--------------------- | :---------: |
| `GND`          | ➜   | `GND`                  | 6           |
| `TXD`          | ➜   | `GPIO14` (RX)          | 8           |
| `RXD`          | ➜   | `GPIO15` (TX)          | 10          |

### Fazendo algumas configurações

#### Habilitando a Porta Serial no Raspberry Pi 3

Digite `sudo raspi-config` no terminal e siga as instruções:

1. Vá em `Interface Options`
2. Selecione `Serial Port`

Lá, você deve desabilitar o **shell de login via serial** e habilitar a **interface serial de hardware**.

#### Problema de Desvio de Clock UART (Desabilitando o Bluetooth)

> [!WARNING]
> Como a taxa de transmissão (baud rate) da porta padrão flutuava com as mudanças de clock da CPU (causando erros de enquadramento e corrupção de dados), o Bluetooth deve ser desabilitado.

Acesse o arquivo de configuração de boot do Pi executando `sudo nano /boot/firmware/config.txt` ou `sudo nano /boot/config.txt`, dependendo da versão do sistema operacional.

Adicione a seguinte linha ao arquivo:

```ini
dtoverlay=disable-bt
```

Para verificar se tudo deu certo, execute:

```bash
ls -l /dev/serial0
```

A saída deve mostrar o seguinte:

```console
lrwxrwxrwx 1 root root 5 Oct 29 01:46 /dev/serial0 -> ttyAMA0
```

#### Concedendo acesso permanente de leitura/escrita à interface serial

Execute este comando:

```bash
sudo usermod -a -G dialout $USER
```

> [!NOTE]
> Este comando é necessário, caso contrário o seu usuário não terá permissão para gravar dados na interface serial e erros do tipo **permission denied** aparecerão.
