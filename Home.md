# Getting started!

### Para rodar o projeto, é preciso antes fazer algumas configurações de ambiente, e o download de alguns componentes.

1º: Fazer o download do [Java 8](http://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html) e [Maven](http://maven.apache.org/download.cgi), e configura-los de acordo com este [tutorial] (http://www.mkyong.com/maven/how-to-install-maven-in-windows/).

2º: Fazer o download do [NodeJs](http://www.mkyong.com/maven/how-to-install-maven-in-windows/).

3º: Fazer o download do [WampServer](http://www.wampserver.com/en/).

4º: Após rodar o WampServer, clicar no ícone na barra de tarefas e abrir o phpMyAdmin, e lá criar um novo bd com o nome cebolutions.

5º: Entrar no diretório do projeto, na pasta _`site`_ e rodar os seguintes comandos: `npm install`, `npm install bower` e `bower install`.

6º: Com o projeto já aberto no eclipse, abrir e criar uma nova `external tools configuration`; Em `location` colocar o path onde está seu maven, e em `working directory` colocar o path do diretorio do projeto; Em `arguments`, colar o seguinte trexo: `clean tomcat7:run -Dspring.profiles.active=dev`. Na aba `Enviroment`, criar um new, e preencher da seguinte maneira: `Name: MAVEN_OPTS` , `value: -Djava.compiler=NONE-Xms256m -Xmx256m -XX:+UseParallelGC -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=9090`, e essa parte está concluída.

7º: Ainda no eclipse, abrir e criar uma nova `debug configuration`; Selecionar o path de seu projeto, e preecher `Host: localhost` e `Port: 9090`.

8º: Para finalmente rodar o projeto, rodar o wampServer, executar o item criado no item 6, executar o item criado no item 7, e na pasta `\src\main\webapp\site` executar o cammand `gulp serve`.

## Obs: 
**Junto ao projeto existe uma pasta chamada `www` contendo todas as imagens utilizadas no projeto. Para utiliza-las, clicar no icone do wamp server e escolher a opção `www directory`. O conteúdo da nossa pasta _www_ deve ser inserido nessa pasta `www directory` de sua maquina.**