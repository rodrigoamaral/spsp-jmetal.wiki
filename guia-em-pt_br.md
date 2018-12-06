# spsp-jmetal

Instruções de uso em português brasileiro.

## Baixando o código

    $ git clone https://github.com/rodrigoamaral/spsp-jmetal.git

## Configurando a IDE

O spsp-jmetal foi originalmente desenvolvido usando o [IntelliJ IDEA](https://www.jetbrains.com/idea/), mas pode ser facilmente configurado para desenvolvimento com outras IDEs. As instruções nesta página referem-se ao IntelliJ IDEA versão 2016.3.7.

1. Após baixar o código do repositório, abra o IntelliJ e selecione "Import Project" na tela inicial 
1. Selecione a pasta onde está o código
1. Na tela seguinte, selecione "Import project from external model" e escolha o modelo de projeto Gradle
1. Em seguida, marque a opção "Use gradle wrapper task configuration"

Após isso, o Gradle fará a atualização e configuração das bibliotecas necessárias e o projeto deverá compilar sem problemas.

## Executando experimentos

A classe principal para execução de experimentos é `DSPSPExperimentApp`. Para rodar um experimento pela IDE, é necessário configurar os parâmetros de execução no menu "Run > Edit Configurations...". No campo "Program arguments" informe o parâmetro de linha de comando que configura o caminho do arquivo JSON de configuração do spsp-jmetal que será usado no experimento. Por exemplo:

    -s project-conf/settings-complete.json

onde `-s` é a opção de linha de comando que indica o arquivo de configuração (**s**ettings)


