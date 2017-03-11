A configuração do ambiente se faz necessário para a execução de um sistema distribuído, para tal é recomendável a utilização de um sistema operacional Linux, a distro escolhida foi o Ubuntu 16.04 LTS.

#Hadoop

_Hadoop_ é um sistema computacional distribuído que oferece agilidade na análise de arquivos extensos. Possui robustez contra falhas nos nodos do cluster através de serviços que monitoram os nodos(mestre e escravo) e a aplicação que manuseia os arquivos. 


##Modo Single-Node

###Instalando Java
A instalação do Java se faz necessário já que o Hadoop usa a JVM como plataforma e execução de seus códigos.
A Apache recomenda o uso da **JDK** oficial da Oracle ao invés da versão Open-Source **OpenJDK**. 

1. Caso tenha o OpenJDK instalado, remova.<br> `sudo apt-get purge openjdk*`

2. Adicione um repositório não oficial, mas confiável para efetuar o download do instalador da JDK.<br>
 `sudo add-apt-repository ppa:webupd8team/java`
 
3. Atualiza os pacotes:<br> `sudo apt-get update`

4. Instale a última versão do Java 8:<br> `sudo apt-get install oracle-java8-installer`

3. Verifique a instalação:<br> `java -version` 

4. Verifique o caminho de sua instalação, será importante nos próximos passos:<br> 
 `update-alternatives --config java`

###Adicionando usuário dedicado ao Hadoop
É recomendável criar um usuário próprio para manipulação do Hadoop.

1. Crie um grupo de usuário:<br> `sudo addgroup hadoop`
2. Crie o usuário _hduser_ e adicione no grupo Hadoop:<br> `sudo adduser --ingroup hadoop hduser`
3. Adicione uma senha (recomendável)
4. Adicione _hduser_ para o grupo de super usuários:<br> `sudo adduser hduser sudo`

###Instalar e configurar SSH
Nesta etapa será feito a instalação do SSH e criar certificados de autenticação para o usuário.

1. Instalação:<br> `sudo apt-get install ssh`
2. Logue como _hduser_:<br> `su hduser`
3. Gere os pares de chave de autenticação:<br> `ssh-keygen -t rsa -P ""`
4. Este comando adiciona a chave recém criada para a lista de chaves autorizadas:<br> 
`cat $HOME/.ssh/id_rsa.pub >> $HOME/.ssh/authorized_keys`
5. Cheque se o ssh está funcionando, a versão é exibida na tela:<br> `ssh localhost`

###Instalação do Hadoop
A versão estável no dia que escrevi este documento é a versão 2.7.3, caso queira alterar insira o link no navegador removendo as duas últimas barras:

1. Download:<br> `wget http://mirrors.sonic.net/mirrors/apache/hadoop/common/hadoop-2.7.3/hadoop-2.7.3.tar.gz`
2. Extração:<br> `tar xvzf hadoop-2.7.3.tar.gz`
3. Cria uma pasta hadoop:<br> `sudo mkdir /usr/local/hadoop `
4. Entre na pasta extraída **e** mova para uma pasta Hadoop:<br> `sudo mv * /usr/local/hadoop`
5. Dê permissões da pasta ao usuário _hduser_:<br> `sudo chown -R hduser:hadoop /usr/local/hadoop`

###Modificando as configurações de arquivos do Hadoop
Bom, eu uso o **nano**, mas você pode usar qualquer editor para salvar o arquivo. Precisamos do endereço do nosso java, no meu caso: **/usr/lib/jvm/java-8-oracle**. Então digite por exemplo nano + o arquivo. 
**OBS: Pode haver incompatibilidade com o formato do arquivo xml, é necessário
retirar a '?' da tag inicial e fechar as tags.** 
Arquivos que serão modificados:

1. `~/.bashrc`
2. `/usr/local/hadoop/etc/hadoop/hadoop-env.sh`
3. `/usr/local/hadoop/etc/hadoop/hdfs-site.xml`
4. `/usr/local/hadoop/etc/hadoop/core-site.xml`
5. `/usr/local/hadoop/etc/hadoop/mapred-site.xml.template`

> Bashrc

Este comando adiciona os endereços e atalhos do hadoop. Adicione ao fim da linha:<br> 
`sudo nano ~/.bashrc`

```
\#HADOOP VARIABLES START
export JAVA_HOME=/usr/lib/jvm/java-8-oracle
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
```

> hadoop-env.sh

`sudo nano /usr/local/hadoop/etc/hadoop/hadoop-env.sh`

export JAVA_HOME=/usr/lib/jvm/java-8-oracle

> hdfs-site.xml

Precisamos configurar cada host no cluster. Vamos especificar os diretórios do nameNode e dataNode no host. Vamos criar as pastas com eles: <br>
`sudo mkdir -p /usr/local/hadoop_store/hdfs/namenode `<br>
`sudo mkdir -p /usr/local/hadoop_store/hdfs/datanode `<br>
`sudo chown -R hduser:hadoop /usr/local/hadoop_store`<br>

Agora editamos o arquivo hdfs-site.xml:<br>
`sudo nano /usr/local/hadoop/etc/hadoop/hdfs-site.xml`

```xml
<configuration> 
 <property> 
  <name>dfs.replication</name> 
  <value>1</value> 
  <description>Default block replication. 
  The actual number of replications can be specified when the file is created. 
  The default is used if replication is not specified in create time. 
  </description> 
 </property> 
 <property> 
   <name>dfs.namenode.name.dir</name> 
   <value>file:/usr/local/hadoop_store/hdfs/namenode</value> 
 </property> 
 <property> 
   <name>dfs.datanode.data.dir</name> 
   <value>file:/usr/local/hadoop_store/hdfs/datanode</value> 
 </property> 
</configuration>
```
> core-site.xml

Crie um diretório tmp e dê permissões a ele: <br>
`sudo mkdir -p /app/hadoop/tmp `<br>
`sudo chown hduser:hadoop /app/hadoop/tmp `

Agora mude o arquivo core:<br>
`sudo nano /usr/local/hadoop/etc/hadoop/core-site.xml `

```xml
<configuration> 
 <property> 
  <name>hadoop.tmp.dir</name> 
  <value>/app/hadoop/tmp</value> 
  <description>A base for other temporary directories.</description> 
 </property> 
 <property> 
  <name>fs.default.name</name> 
  <value>hdfs://localhost:54310</value> 
  <description>The name of the default file system.  A URI whose 
	  scheme and authority determine the FileSystem implementation.  The 
	  uri's scheme determines the config property (fs.SCHEME.impl) naming 
	  the FileSystem implementation class.  The uri's authority is used to 
	  determine the host, port, etc. for a filesystem.</description> 
 </property> 
</configuration>
```

> mapred-site.xml.template

Renomeie o arquivo indicado template:<br> 
`cp /usr/local/hadoop/etc/hadoop/mapred-site.xml.template /usr/local/hadoop/etc/hadoop/mapred-site.xml `
<br>
`sudo nano /usr/local/hadoop/etc/hadoop/mapred-site.xml `

```xml
<configuration> 
 <property> 
  <name>mapred.job.tracker</name> 
  <value>localhost:54311</value> 
  <description>The host and port that the MapReduce job tracker runs  at.  
             If "local", then jobs are run in-process as a single map  and reduce task. 
  </description> 
 </property> 
</configuration>
```
###Formatar sistema de arquivos Hadoop 
Formate o sistema de arquivo criado, com o usuário hduser e na raiz do terminal:<br> 
`hadoop namenode –format`

Caso o comando não seja reconhecido, entre na pasta do hadoop e digite:<br>
`bin/hadoop namenode -format`

###Inicialize o Hadoop

Navegue para:<br> `cd /usr/local/hadoop/sbin `

Inicie os processos, como o Yarn, HDFS, DataNodes e NameNodes na pasta bin execute o comando: **start-all.sh** 
Talvez pedirá senha para cada serviço iniciado, após isso verifique se os serviços foram iniciados com o comando: jps. Deverá aparecer algo como:

**9026 NodeManager**<br>
**7348 NameNode**<br>
**9766 Jps**<br>
**8887 ResourceManager**<br>
**7507 DataNode**

Também é possível verificar pelo localhost, vá no seu navegador e entre no endereço: http://localhost:50070/

##Modo Distribuído
O Hadoop trabalha em uma arquitetura do tipo "Mestre x Escravo", normalmente uma máquina do cluster é designada como _NameNode_ e a outra máquina como _JobTracker_, estes são os reais "nós mestres". O restante das máquinas do cluster, tanto os _DataNodes_ como os _TaskTracker_ são os "nós escravos".

###Configuração de Ip's
Em nosso exemplo teremos três máquinas, uma com master e dois slaves. Verifique os ip's de suas máquinas e mude conforme seu caso.

1. Edite o arquivo /etc/hosts/ no nó master;<br>
`127.0.0.1 master`
`192.168.2.11 slave-1`
`192.168.2.12 slave-2`

2. Verifique a configuração nas máquinas;
`sudo hostname -f`

3. Edite o arquivo /etc/hosts/ nas máquinas escravas;<br>
`192.168.2.10 master`
`127.0.0.1 slave-1`
`192.168.2.12 slave-2`

4. Verifique a configuração em casa slave;
`hostname -f`

5. Configure o ssh para que possa ser autorizado a troca de dados no cluster. Dando permissão para que elas possam se conectar.
Replique os comandos abaixo em casa máquina do cluster:<br>

`# ssh-keygen -t rsa `
`# ssh-copy-id -i ~/.ssh/id_rsa.pub [hduser]@master `
`# ssh-copy-id -i ~/.ssh/id_rsa.pub [hduser]@slave-1 `
`# ssh-copy-id -i ~/.ssh/id_rsa.pub [hduser]@slave-2 `

Cheque se a configuração foi executada com sucesso. Execute o comando abaixo e deverá logar nas máquinas sem a requisição de uma senha.

\# ssh master 
\# exit ( fazendo logout)
\# ssh slave-1
\# exit ( fazendo logout)
\# ssh slave-2
\# exit ( fazendo logout)







***

Referências:
...







