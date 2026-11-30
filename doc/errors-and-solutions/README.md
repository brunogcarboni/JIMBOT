# Acessando a FPGA e usando o ARM como fonte de clock

1. Dentro do diretório do Vivado, abra um terminal, digite `xsct` e pressione `Enter`.

2. Em seguida:
    ```shell
    connect
    targets -set -filter {name =~ "ARM*#0"}
    rst -processor
    ```
    
3. Por fim, vá até `vivado_projects/{vivados_prj_name}.gen/sources_1/bd/zynq_processing_system7_0_0/` e abra um terminal (nesta pasta), depois escreva isto:

    ```shell
    source ps7_init.tcl
    ps7_init
    ps7_post_config
    ```
Esses comandos reiniciam o núcleo ARM dentro do SoC Zynq e o preparam para ser usado pelos programas em espaço de usuário.