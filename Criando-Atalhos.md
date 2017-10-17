Como você pode reparar nas instalações anteriores, as aplicações não geram um atalho para facilitar a execução, é necessário navegar até o diretório escolhido na instalação para então ser necessário executar o **shell** do arquivo.

O objetivo deste post é apresentar uma ferramenta que facilita a execução dos softwares necessários em nosso dia-a-dia como estudante/profissional de Data Science. Dito isso, vamos ao que realmente interessa.

***

1. Precisaremos do gerenciador de janelas da própria Gnome e o **gsku**, que nada mais que a interface sudo do Gnome

- `sudo apt-get install gnome-panel` <br />
- `sudo apt-get install gksu` <br />
- `sudo apt-get update` <br />

2. Agora vamos executar o software para criar nossos lançadores:

- `sudo gnome-desktop-item-edit /usr/share/applications/ --create-new` <br />

* **sudo** : dará poderes de administrador (super user do) 

* **gnome-desktop-item-edit**: programa que será executado

* **/usr/share/applications/** : local onde será criado o lançador / atalho 

* **-- create-new** : cria novo lançador / atalho <br />

3. O programa será exibido e deveremos preencher os campos, apenas o comentário e imagem não são obrigatórios, mas é recomendado seu preenchimento para facilitar a busca.

O detalhe que devemos observar é o campo comando, na qual devemos informar o comando **gsku**, assim executaremos nossa aplicação como root.

[![Captura_de_tela_de_2017-10-16_23-13-16.png](https://s5.postimg.org/t8uu52irb/Captura_de_tela_de_2017-10-16_23-13-16.png)](https://postimg.org/image/g4p9sdqpf/) 


