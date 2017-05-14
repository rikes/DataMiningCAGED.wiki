# Aplicações para armazenagem e processamento de dados

Nos próximos passos irei abordar como configurei meu ambiente com **Pentaho kettle** para extrair dados das fontes utdilizadas, inserindo-os em uma base de dados MySQL e MongoDB.

## Instalando o JAVA 8

O Pentaho foi desenvolvido na plataforma Java, para a versão que iremos utilizar do Kettle precisamos ter a versão mais recente do Java 8 instalado, para isso vamos atualizar nossos repositórios e instalar a versão mais recente do Java.
Lembrando que o Ubuntu não tem mais o Oracle JDK em seus repositórios, por se tratar de um código proprietário, portanto, instalaremos a _OpenJDK_.
 
1. Atualiza os pacotes:<br> `sudo apt-get update`

2. Instale o Java OpenJDK: <br> `sudo apt-get install default-jdk`

3. Verifique a instalação:<br> `java -version` 

4. Verifique o caminho de sua instalação:<br> `update-alternatives --config java`

5. Configure o Java Home:<br> `sudo nano /etc/environment`

6. Adicione na última linha o local de instalação:<br> `JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64/" `

7. Verifique se foi configurada com sucesso:<br>  `echo $JAVA_HOME`


## Pentaho Data Integration (Kettle)

Depois de instalar o Java 8 e os repositórios do Ubuntu, faremos o download do arquivo em seu [repositório](https://sourceforge.net/projects/pentaho/files/Data%20Integration/). O arquivo que obtemos é semelhante a este: _pdi-ce-7.0.0.0.25.zip_.

1. Cria uma pasta para mover os arquivos de instalação:<br> `sudo mkdir /opt/pentaho` 

2. Extraia o arquivo na pasta _opt/pentaho_:<br> `sudo unzip pdi-ce-7.0.0.0.25.zip -d /opt/pentaho`

3. Vá até a pasta extraída e dê permissão a todos os arquivos do tipo _.sh_:<br> `sudo chmod 755 *.sh`

4. Antes de executar atualize instale a biblioteca _libwebkitgtk_ e atualize seus repositórios:<br>
`sudo apt-get install libwebkitgtk-1.0-0 && sudo apt-get update`

4. Execute o PDI na pasta de instalação (/opt/pentaho/-data-integration) com o seguinte comando: <br> `./spoon.sh`

## MoongoDB

## PostgreSQL

# 