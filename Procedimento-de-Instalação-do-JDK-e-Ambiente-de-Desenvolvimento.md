# Guia Passo a Passo

1.	Primeiramente, verifique se o **JDK** está instalado na máquina (**JVM não é suficiente**). Caso não estiver instalado, acesse a guia de downloads do site da [Oracle](http://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html) e efetue o download gratuito do JDK 8u161. Escolha a plataforma que desejar.

![SITE JDK](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%201%20-%20Baixar%20JDK/Site_JDK.png)

2.	Depois de feito o download e instalação, atualize a variável de ambiente PATH acrescentando o caminho completo do compilador C:\Arquivos de programas\Java\jdk8.0.0_161\bin.

* Para isso, acesse o menu “Iniciar”, digite “Variáveis” e clique em “Editar as Variáveis de Ambiente do Sistema”.

![PATH_1](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%202%20-%20Atualiza%C3%A7%C3%A3o%20da%20variavel%20PATH/Atualiza%C3%A7%C3%A3o%20de%20variavel%20PATH%20(1).png)

* Após isso, clique em “Variáveis de Ambiente”.

![PATH_2](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%202%20-%20Atualiza%C3%A7%C3%A3o%20da%20variavel%20PATH/Atualiza%C3%A7%C3%A3o%20de%20variavel%20PATH%20(2).PNG)

* Localize a variável “**PATH**” na tabela de “Variáveis do Sistema” e efetue um duplo clique sobre ela.

![PATH_3](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%202%20-%20Atualiza%C3%A7%C3%A3o%20da%20variavel%20PATH/Atualiza%C3%A7%C3%A3o%20de%20variavel%20PATH%20(3).PNG)

* Na tela que se abrir, clique em “Novo” e informe o caminho de instalação do seu JDK, anteriormente C:\Arquivos de programas\Java\jdk8.0.0_161\bin.

![PATH_4](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%202%20-%20Atualiza%C3%A7%C3%A3o%20da%20variavel%20PATH/Atualiza%C3%A7%C3%A3o%20de%20variavel%20PATH%20(4).PNG)

3.	Na tela de Variáveis de Ambiente, mais especificamente na tabela de “Variáveis do Sistema”, clique em “Novo”.
* Depois, defina o nome da variável como “**JAVA_HOME**” e, em seu valor, cole o caminho C:\Arquivos de programas\Java\jdk8.0.0_161.

![HOME_1](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%203%20-%20Variavel%20JAVA_HOME/JAVA_HOME.PNG)

4.	Após essas configurações, efetue o download e instalação da ferramenta Apache Tomcat, que pode ser baixada através do próprio site [Tomcat](https://tomcat.apache.org/download-80.cgi#8.5.29), seguindo o versionamento mais adequado para seu caso.

 ![SITE_TOMCAT](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%204%20-%20Instala%C3%A7%C3%A3o%20TomCat/Site_Tomcat.png)

Para conferir o guia completo de instalação da ferramenta **Apache** **Tomcat**, acesse o nosso [tutorial](https://github.com/TatiTheFreaK/UnimepEngSw01/wiki/Procedimento-de-Instala%C3%A7%C3%A3o-da-Ferramenta-Apache-Tomcat).

5.	Após instalação da ferramenta **Apache Tomcat**, efetue os seguintes passos:
* Acesse o menu “Iniciar”, digite “Variáveis” e clique em “Editar as Variáveis de Ambiente do Sistema”.

![CATALINA_1](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%202%20-%20Atualiza%C3%A7%C3%A3o%20da%20variavel%20PATH/Atualiza%C3%A7%C3%A3o%20de%20variavel%20PATH%20(1).png)

* Após isso, clique em “Variáveis de Ambiente”.

![CATALINA_2](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%202%20-%20Atualiza%C3%A7%C3%A3o%20da%20variavel%20PATH/Atualiza%C3%A7%C3%A3o%20de%20variavel%20PATH%20(2).PNG)

* Na tabela de “Variáveis do Sistema”, clique sobre o botão “Novo”. Defina o nome da variável como “**CATALINA_HOME**” e, em seu valor, informe o caminho de instalação do da ferramenta Apache Tomcat, como por exemplo C:\Arquivos de programas\Apache Software Foundation\Tomcat 8.5. É importante verificar o caminho correto onde se encontra a ferramenta.

![CATALINA_3](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%205%20-%20Variavel%20CATALINA_HOME/CATALINA_HOME.PNG)

6.	Na mesma tela, na tabela “Variáveis do Sistema”, clique sobre o botão “Novo”.
* Em seguida, defina o nome da variável como “**CLASSPATH**” e, em seu valor, informe o caminho para o arquivo “servlet”, contido na pasta “lib” no local onde foi instalado a ferramenta **Apache Tomcat**. Exemplo, C:\Arquivos de programas\Apache Software Foundation\Tomcat 8.5\lib\servlet-api.jar. É importante verificar o caminho correto onde se encontra a ferramenta.

![CLASSPATH_1](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%206%20-%20Variavel%20CLASSPATH/CLASSPATH.PNG)

7.	Após essas configurações, efetue o download e instalação da **IDE Eclipse**, contida em seu site [oficial](http://www.eclipse.org/downloads/).

![SITE_ECLIPSE](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%207%20-%20Instala%C3%A7%C3%A3o%20do%20Eclipse/Site_Eclipse.png)

Para conferir o guia completo de instalação da ferramenta **Eclipse**, acesse o nosso [tutorial](https://github.com/TatiTheFreaK/UnimepEngSw01/wiki/Procedimento-de-Instala%C3%A7%C3%A3o-da-IDE-Eclipse).

Após a instalação, a IDE necessita ser configurada corretamente. Para isso, acesse nosso [tutorial](https://github.com/TatiTheFreaK/UnimepEngSw01/wiki/Procedimento-de-Configura%C3%A7%C3%A3o-da-IDE-Eclipse) completo.

Após seguidos todos os passos de instalação, o ambiente estará pronto para ser utilizado.