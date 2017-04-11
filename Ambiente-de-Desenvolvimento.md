Apesar do ecossistema Hadoop ser construído em cima do JVM, JAva não é a única opção para programadores. Ao se utilizar o framework _MapReduce_ podemos trabalhar com outras linguagens como C++, R  e Python. Tudo isso através de utilitários disponíveis para Hadoop, junto com a sua instalação temos o utilitário _Hadoop Streaming_, que vem empacotado em um arquivo JAR.


# Python

Precisamos baixar e instalar os pacotes Python disponibilizados nos repositórios linux ou baixar os fontes diretamente no [site](https://www.python.org/downloads/). 
Primeiro vamos atualizar os pacotes locais existentes.

`sudo apt-get update && sudo apt-get -y upgrade`

Ao adicionar a flag `-y` estamos informando que concordados de imediato com os termos de aceitação.
Por padrão o Ubuntu já vem com o Python instalado em sua versão 2.7, em versões mais novos do sistema operacional já é possível contar com a versão 3.x do python, então provavelmente não será necessário sua instalação. Você poderá usar os repositórios para efetuar a sua instalação ou efetuar o download dos arquivos necessários no link postado logo acima.

- Verificando versão:<br> `python3 -V`

- Caso não aparece a versão 3.x, instale-a:<br> `sudo apt-get install python3` 

- Python possuí seu próprio gerenciador de pacotes, sua instalação se faz necessário para utilização de novas bibliotecas e complementos do Python: <br> `sudo apt-get install -y python3-pip`

## Complementos do Python

O Python em si é uma excelente linguagem, não abordarei os motivos aqui, mas ela está bem difundida e pode estar presente em todos os ambientes possíveis. Considerada a preferida por profissionais que trabalham com manipulação de dados.
Nos próximos passos mostrarei diversos pacotes e até mesmo ambientes para se desenvolver códigos ricos e com facilidade utilizando Python.
Antes de mostrar cada um dos itens faça a instalação de um conjunto de pacotes considerados essenciais pela comunidade, alguns deles já deverão existir em sua máquina.

`sudo apt-get install build-essential libssl-dev libffi-dev python-dev`

### Numpy

Após instalarmos o gerenciador de pacotes do Python, poderemos buscar bibliotecas que ajudem no desenvolvimento de nossas aplicações. O **Numpy** é um dos pacotes mais básicos para o Python, voltado principalmente para matemáticos e cientista de dados.

`pip3 install numpy`

### Ambiente virtual

Python permite a você criar um ambiente virtual isolado de outros projetos em Python, garantindo assim, que cada um de seus projetos terão seu próprio conjunto de dependências que não conflitaram com outros projetos. Isso te assegura a usar pacotes de terceiros sem que haja problemas críticos em seu ambiente, permitindo um maior controle sobre os pacotes que você esteja trabalhando.
Será necessário instalar o pacote `venv`, em seguida usaremos o comando `pyvenv` que criará nosso ambiente virtual:

- Instalação: <br> `sudo apt-get install -y python3-venv`

- Criamos uma pasta para teste: <br> `mkdir amb cd amb`

- Criamos o ambiente: <br> `pyvenv my_amb`

- Podemos os arquivos criado e o tamanho da pasta: <br> `ls my_amb/ && du -csh`

- Para começar a utilizar este ambiente é necessário ativá-lo: <br> `source my_amb/bin/activate`





