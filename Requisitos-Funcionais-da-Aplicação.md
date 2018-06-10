# Definição

Os requisitos funcionais de uma aplicação são aqueles relacionados às suas funcionalidades disponíveis. Ou seja, o que o sistema tem a oferecer para o usuário.

São elas que fazem o sistema ser interessante e viável para uso, ajudando a facilitar a vida do usuário através das possibilidades oferecidas. Nesse tópico, serão citadas as principais funcionalidades da aplicação.

## Funcionalidades

Se tratando da aplicação de Carros, em uma visão geral, as funcionalidades são:

1. **Inserção de registros**. No caso, de carros. A inserção permite o preenchimento de nomes, modelos, longitude e latitude.

2. **Alteração de registros**. Possibilita a alteração de um carro já cadastrado, em que todos os seus campos são alteráveis.

3. **Exclusão de registros**. Utilizada para remover o cadastro de um carro, através de poucos cliques.

4. **Listagem de registros**. Utilizada para exibir, em forma de lista, todos os carros cadastrados. É possível também escolher o tipo do carro, que fará com que apenas carros daquele tipo sejam exibidos. Também é permitido exibir todos.

5. **Pesquisa de registros**. Permite que um carro seja buscado pelo seu nome.

Além disso, a **interface** é bastante polida e de fácil uso, permitindo que usuários menos experientes não tenha problemas durante a utilização.

![Site](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%2014%20-%20Requisitos%20Funcionais/Site.jpg?raw=true)

## Estrutura

Em seu embasamento, existem as seguintes classes que sustentam o funcionamento das funções:

1. BaseDAO.
2. Carro.
3. CarroDAO.
4. CarroService.
5. HibernateDAO.
6. ListaCarros.
7. Response.
8. ResponseWithURL.
9. UploadService.
10. CarrosResource.
11. GsonMessageBodyHandler.
12. Hello1Resource.
13. HelloResource.
14. MyApplication.

Além dessas, há também classes utilizadas para testes. São elas:

1. CarroTest.
2. CloundStorageTest.
3. CloudStorageUploadTest.
4. RestTest.
5. SpringUtil.
6. UploadServiceTest.

A imagem a seguir demonstra com mais detalhes a estrutura da aplicação:

![Estrutura](https://github.com/TatiTheFreaK/UnimepEngSw01/blob/master/img/Passo%2014%20-%20Requisitos%20Funcionais/estrutura.jpg?raw=true)
