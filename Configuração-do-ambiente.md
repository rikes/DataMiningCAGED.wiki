A configuração do ambiente se faz necessário para a execução de um sistema distribuído, para tal é recomendável a utilização de um sistema operacional Linux, a distro escolhida foi o Ubuntu 16.04 LTS.

#Hadoop

_Hadoop_ é um sistema computacional distribuído que oferece agilidade na análise de arquivos extensos. Possui robustez contra falhas nos nodos do cluster através de serviços que monitoram os nodos(mestre e escravo) e a aplicação que manuseia os arquivos. 


##Modo Single-Node

###Instalando Java
A instalação do Java se faz necessário já que o Hadoop usa a JVM como plataforma e execução de seus códigos.


1. Atualiza os pacotes: `sudo apt-get update`

2. Instale a última versão do Java: `sudo apt-get install default-jdk`

3. Verifique a instalação:`java -version` 

4. Verifique o caminho de sua instalação, será importante nos próximos passos:  `update-alternatives --config java`

###Adicionando usuário dedicado ao Hadoop
É recomendável criar um usuário próprio para manipulação do Hadoop.

1. Crie um grupo de usuário: `sudo addgroup hadoop Adding group`
2. Crie o usuário _hduser_ e adicione no grupo Hadoop: `sudo adduser --ingroup hadoop hduser`
3. Adicione uma senha (recomendável)
4. Adicione _hduser_ para o grupo de super usuários: `sudo adduser --ingroup hadoop hduser`

###Instalar e configurar SSH
Nesta etapa será feito a instalação do SSH e criar certificados de autenticação para o usuário.

1. Instalação: `sudo apt-get install ssh`
2. Logue como _hduser_: `su hduser`
3. Gere os pares de chave de autenticação: `ssh-keygen -t rsa -P ""`
4. Este comando adiciona a chave recém criada para a lista de chaves autorizadas: `cat $HOME/.ssh/id_rsa.pub >> $HOME/.ssh/authorized_keys`
5. Cheque se o ssh está funcionando, a versão é exibida na tela: `ssh localhost`

###Instalação do Hadoop
A versão estável no dia que escrevi este documento é a versão 2.7.3, caso queira alterar insira o link no navegador removendo as duas últimas barras:

1. Download: `wget http://mirrors.sonic.net/mirrors/apache/hadoop/common/hadoop-2.7.3/`
2. Extração: `tar xvzf hadoop-2.7.3.tar.gz`
3. Cria uma pasta hadoop: `sudo mkdir /usr/local/hadoop `
4. Entre na pasta extraída **e** mova para uma pasta Hadoop: `sudo mv * /usr/local/hadoop`
5. Dê permissões da pasta ao usuário _hduser_: `sudo chown -R hduser:hadoop /usr/local/hadoop`

###Modificando as configurações de arquivos do Hadoop
Bom, eu uso o **nano**, mas você pode usar qualquer editor para salvar o arquivo. Precisamos do endereço do nosso java, no meu caso: **/usr/lib/jvm/java-8-openjdk-amd64**. Então digite por exemplo nano + o arquivo. 
Arquivos que serão modificados:

1. `~/.bashrc`
2. `/usr/local/hadoop/etc/hadoop/hadoop-env.sh`
3. `/usr/local/hadoop/etc/hadoop/hdfs-site.xml`
4. `/usr/local/hadoop/etc/hadoop/core-site.xml`
5. `/usr/local/hadoop/etc/hadoop/mapred-site.xml.template`

> Bashrc
Este comando adiciona os endereços e atalhos do hadoop. Adicione ao fim da linha: 

`sudo nano ~/.bashrc`

\#HADOOP VARIABLES START
export JAVA_HOME=**/usr/lib/jvm/java-8-openjdk-amd64**
export HADOOP_INSTALL=/usr/local/hadoop
export PATH=$PATH:$HADOOP_INSTALL/bin
export PATH=$PATH:$HADOOP_INSTALL/sbin
export HADOOP_MAPRED_HOME=$HADOOP_INSTALL
export HADOOP_COMMON_HOME=$HADOOP_INSTALL
export HADOOP_HDFS_HOME=$HADOOP_INSTALL
export YARN_HOME=$HADOOP_INSTALL
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_INSTALL/lib/native
export HADOOP_OPTS="-Djava.library.path=$HADOOP_INSTALL/lib"
\#HADOOP VARIABLES END

> hadoop-env.sh




