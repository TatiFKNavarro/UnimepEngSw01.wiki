# Guia Passo a Passo

Com o Sistema de Gerenciamento de Banco de Dados devidamente instalado, siga os passos a seguir para realizar a criação do Banco de Dados.

Caso não tenha feito a instalação de seu SGBD, confira nosso [tutorial](https://github.com/TatiTheFreaK/UnimepEngSw01/wiki/Procedimento-de-Instala%C3%A7%C3%A3o-do-MYSQL).


1.  No menu "Iniciar", digite **"CMD"**. Após isso, clique com o botão direito do mouse em **"Prompt de Comando"**, selecione **"Executar como Administrador"** e confirme.

![CMD01](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%2010%20-%20Cria%C3%A7%C3%A3o%20Banco%20pelo%20CMD/Comando%20CMD0.png)

2. Em seguida, digite os seguintes comandos, pressionando a tecla **"Enter"** ao final de cada um deles:
* mysql -u root
* create database livro;
* grant all privileges on livro.* to "livro"@"localhost" identified by "livro123";
* flush privileges;
* exit;

![CMD01](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%2010%20-%20Cria%C3%A7%C3%A3o%20Banco%20pelo%20CMD/Comando%20CMD1.png)

3. Após isso, repita o passo 1 e informe o seguintes comandos:
* mysql -u livro -p
* Aqui, informe a senha definida no passo 2, que foi colocada após a sentença **"identified by"**.

![CMD02](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%2010%20-%20Cria%C3%A7%C3%A3o%20Banco%20pelo%20CMD/Comando%20CMD2.PNG)

4. Depois, informe o comando **"show databases;"** e verifique se de fato o Banco de Dados criado aparece na lista exibida. No exemplo, o banco criado é o **"livro"**.

![CMD03](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%2010%20-%20Cria%C3%A7%C3%A3o%20Banco%20pelo%20CMD/Comando%20CMD3.PNG)

5. Após isso, digite **"use livro;"** para que os próximos comandos sejam aplicados ao Banco de Dados criado anteriormente.

![CMD04](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%2010%20-%20Cria%C3%A7%C3%A3o%20Banco%20pelo%20CMD/Comando%20CMD4.PNG)

6. Em seguida, realize a criação da tabela **"carro"**, através do seguinte comando:
* CREATE TABLE 'carro' ('id' bigint(20) NOT NULL AUTO_INCREMENT, 'nome' varchar(255) DEFAULT NULL, 'Descricao' varchar(255) DEFAULT NULL, 'url_foto' varchar(255) DEFAULT NULL, 'url_video' varchar(255) DEFAULT NULL, 'latitude' varchar(255) DEFAULT NULL, 'longitude' varchar(255) DEFAULT NULL, 'tipo' varchar(255) DEFAULT NULL, PRIMARY KEY ('id'));

![CMD05](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%2010%20-%20Cria%C3%A7%C3%A3o%20Banco%20pelo%20CMD/Comando%20CMD5.PNG)

7. Após a criação da tabela, digite **"desc carro;"** para certificar-se de que a mesma foi realmente criada.

![CMD06](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%2010%20-%20Cria%C3%A7%C3%A3o%20Banco%20pelo%20CMD/Comando%20CMD6.PNG)

8. Em seguida, execute uma inserção na tabela **"carro"**. Utilize o seguinte comando:
* insert into carro (nome, descricao, url_foto, url_video, latitude, longitude, tipo)

Ao pressionar **"Enter"**, uma espécie de **"seta"** aparecerá abaixo do comando digitado.

![CMD07](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%2010%20-%20Cria%C3%A7%C3%A3o%20Banco%20pelo%20CMD/Comando%20CMD7.PNG)

9. Nessa **"seta"**, digite o comando a seguir para inserir os valores na tabela:
* values('Ferrari FF', 'Descricao da Ferrari FF', 'http://livroandroid.com.br/livro/carros/esportivos/Ferrari_FF.png', 'http://livroiphone.com.br/carros/esportivos/ferrari_ff.mp4', '44.864010', '10.864010', 'esportivo');

![CMD08](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%2010%20-%20Cria%C3%A7%C3%A3o%20Banco%20pelo%20CMD/Comando%20CMD8.PNG)

10. Após isso, [clique aqui](https://raw.githubusercontent.com/livrowebservices/capitulos/master/backup_carros.sql) para acessar o endereço onde está contido o backup do Banco de Dados.

Em seguida, clique com o botão direito do mouse em qualquer lugar da página e seleciona a opção **"Salvar como..."**

![CMD09](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%2010%20-%20Cria%C3%A7%C3%A3o%20Banco%20pelo%20CMD/Comando%20CMD9.png)

11. Salve o arquivo onde desejar, escolhendo o diretório e pressionando o botão **"Salvar"**. No exemplo, o arquivo está sendo salvo na área de trabalho.

![CMD10](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%2010%20-%20Cria%C3%A7%C3%A3o%20Banco%20pelo%20CMD/Comando%20CMD10.PNG)

12. Por fim, no **Prompt de Comando** chegue até o diretório onde salvou o arquivo de backup e execute os seguintes comandos:
* mysql -u livro -p livro < backup_carros.sql
* Aqui, informe a senha definida no passo 2, que foi colocada após a sentença **"identified by"**.

![CMD11](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%2010%20-%20Cria%C3%A7%C3%A3o%20Banco%20pelo%20CMD/Comando%20CMD11.PNG)

Após isso, a criação do Banco de Dados estará realizada com sucesso.