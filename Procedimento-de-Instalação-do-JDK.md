# Guia Passo a Passo
1.	Primeiramente, verifique se o JDK está instalado na máquina (JVM não é suficiente). Caso não estiver instalado, acesse a guia de downloads do site da [Oracle](http://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html) e efetue o download gratuito do JDK 8u161. Escolha a plataforma que desejar.

2.	Depois de feito o download e instalação, atualize a variável de Ambiente PATH acrescentando o caminho completo do compilador C:\Arquivos de programas\Java\jdk8.0.0_161\bin.
2.1.	Para isso, acesse o menu “Iniciar”, digite “Variáveis” e clique em “Editar as Variáveis de Ambiente do Sistema”.
2.2.	Após isso, clique em “Variáveis de Ambiente”.
2.3.	Localize a variável “PATH” na tabela de “Variáveis do Sistema” e efetue um duplo clique sobre ela.
2.4.	Na tela que se abrir, clique em “Novo” e informe o caminho de instalação do seu JDK, anteriormente C:\Arquivos de programas\Java\jdk8.0.0_161\bin.
3.	Na tela de Variáveis de Ambiente, mais especificamente na tabela de “Variáveis do Sistema”, clique em “Novo”.
3.1.	Depois, defina o nome da variável como “JAVA_HOME” e, em seu valor, cole o caminho C:\Arquivos de programas\Java\jdk8.0.0_161.
4.	Após essas configurações, efetue o download e instalação da ferramenta Apache Tomcat, que pode ser baixada através do próprio site [Tomcat](https://tomcat.apache.org/download-80.cgi), seguindo o versionamento mais adequado para seu caso.
 
5.	Após instalação da ferramenta Apache Tomcat, efetue os seguintes passos:
5.1.	Acesse o menu “Iniciar”, digite “Variáveis” e clique em “Editar as Variáveis de Ambiente do Sistema”.
5.2.	Após isso, clique em “Variáveis de Ambiente”.
5.3.	Na tabela de “Variáveis do Sistema”, clique sobre o botão “Novo”.
5.4.	Na tela que se abrir, defina o nome da variável como “CATALINA_HOME” e, em seu valor, informe o caminho de instalação do da ferramenta Apache Tomcat, como por exemplo C:\Arquivos de programas\Apache Software Foundation\Tomcat 8.0. É importante verificar o caminho correto onde se encontra a ferramenta.

6.	Na mesma tela, na tabela “Variáveis do Sistema”, clique sobre o botão “Novo”.
6.1.	Em seguida, defina o nome da variável como “CLASSPATH” e, em seu valor, informe o caminho para o arquivo “servlet”, contido na pasta “lib” no local onde foi instalado a ferramenta Apache Tomcat. Exemplo, instalação do da ferramenta Apache Tomcat, como por exemplo C:\Arquivos de programas\Apache Software Foundation\Tomcat 8.0. É importante verificar o caminho correto onde se encontra a ferramenta.
6.2.	C:\Arquivos de programas\Apache Software Foundation\Tomcat 8.0\lib\servlet-api.jar.

7.	Após essas configurações, efetue o download e instalação da IDE Eclipse, contida em seu site [oficial](http://www.eclipse.org/downloads/).
 

