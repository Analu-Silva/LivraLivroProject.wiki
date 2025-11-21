## ☕ **Backend**

Esta seção descreve o funcionamento do backend, incluindo a integração externa por meio de endpoints, detalhamento e restrições da API

### ⚙️ **Funcionamento Geral**

#### Microsserviços:

- Auth-service 8900
- User-service 8400
- Discovery-service 8761
- Gateway-service 8765
- Config-service 8888
- Greeting-service 8080
- Book-service 8000
- Currency-service 8100
- Wishlist-service 8011
- Cart-service 8010
- Order-service 8200

#### Contexto Geral:

O sistema desenvolvido é uma API de um marketplace de livros

- O auth-service é responsável pela autenticação do usuário

- O user-service é responsável por lidar com informações do usuário exceto e-mail e senha

- O discovery-service é responsável pelo registro dos microsserviços utilizando o Eureka

- O gateway-service é responsável pela permissão do usuário para ou não rotas protegidas e o redirecionamento para o microsseriço desejado

- O config-service é responsável pela centralização de configurações

- O greeting-service foi um mini-projeto inicial para relembrarmos os conceitos da criação de uma API Spring

- O book-service é responsável por lidar com as informações dos livros, tendo conversão de moeda pelo currency-service

- O currency-service é responsável pela conversão de moedas consultando a API do Banco Central e, caso não funcione, as conversões definidas no banco de dados do currency-service

- O wishlist-service é responsável por gerenciar a lista de desejos do usuário, armazenando livros que o usuário tem interesse em comprar

- O cart-service é responsável por administrar o carrinho de compras do usuário

- O order-service é responsável pelo registro dos pedidos já finalizados

---

### 🚪 **Endpoints**

#### Auth-service

Cadastro:
- http://localhost:8765/auth/signup (POST)
  - Campos: name, email, password, phoneNumber, cpf, dateOfBirth, userImageUrl, userGenreId e description

Login:
- http://localhost:8765/auth/signin (POST)
  - Campos: email e password

Atualiza credenciais:
- http://localhost:8765/ws/auth/credentials/{id-usuário} (PATCH)
  - Campos: email e/ou password

Retorna email:
- http://localhost:8765/ws/auth/{id-usuário} (GET)

Deleta conta:
- http://localhost:8765/ws/auth/deleteAccount/{id-usuário} (DELETE)

&nbsp;

#### User-service

Cadastra endereço:
- http://localhost:8765/ws/profile/{id-usuário}/address (POST)
  - Campos: cep, city, state, neighborhood(bairro), street, streetNumber(número da casa), complement

Atualiza endereço:
- http://localhost:8765/ws/profile/{id-usuário}/address (PATCH)
  - Campos: cep e/ou city e/ou state e/ou neighborhood(bairro) e/ou street e/ou streetNumber(número da casa) e/ou complement

Retorna endereço:
- http://localhost:8765/ws/profile/{id-usuário}/address (GET)

Atualiza (algumas) informações do cadastro:
- http://localhost:8765/ws/profile/{id-usuário}/info (PATCH)
  - Campos: name e/ou phoneNumber e/ou dateOfBirth

Retorna (algumas) informações do cadastro:
- http://localhost:8765/ws/profile/{id-usuário}/info (GET)

Atualiza Detalhes (informações do perfil):
- http://localhost:8765/ws/profile/{id-usuário}/details (PATCH)
  - Campos: userImageUrl e/ou userGenreId e/ou description

Retorna Detalhes (informações do perfil):
- http://localhost:8765/ws/profile/{id-usuário}/details (GET)

Retorna lista de vendedores:
- http://localhost:8765/profile/sellers (GET)

&nbsp;

#### Book-service

Cadastra livro:
- http://localhost:8765/ws/books (POST)
  - Campos: imagesUrl, title, price, currency, numberOfPages, genresId, bookConditionId, numberOfYears, isbn, bookLanguageId, publisher, stock, author, description

    **OBS:** imagesUrl é um array de strings e genresId é um array de números

Atualiza livro:
- http://localhost:8765/ws/books/{id-livro} (PATCH)
  - Campos: imagesUrl e/ou title e/ou price e/ou currency e/ou numberOfPages e/ou genresId e/ou bookConditionId e/ou numberOfYears e/ou isbn e/ou bookLanguageId e/ou publisher e/ou stock e/ou author e/ou description

    **OBS:** imagesUrl é um array de strings e genresId é um array de números

Retorna informações por id do livro:
- http://localhost:8765/books/{id-livro}/BRL (GET)

Retorna lista livros:
- http://localhost:8765/books/BRL (GET)

Retorna lista de livros por ordem de preço:
- http://localhost:8765/books/BRL?currency={USD,BRL...}&sort=price,desc(ou-asc) (GET)

  **OBS:** Não é possível ordenar os livros independentemente da moeda, então vai ordenar em ordem de/crescente valores de uma moeda específica e não de todas as moedas

Retorna lista de livros por gênero literário:
- http://localhost:8765/books/BRL?genreId={número-gênero-literário} (GET)

Retorna livros por vendedor:
- http://localhost:8765/books/BRL?seller={id-seller} (GET)

Pesquisa o nome do livro:
- http://localhost:8765/books/BRL?search={título-pesquisa} (GET)

  **OBS:** Pode ser só uma parte do título do livro que funciona

Retorna informações do livro por id (mas não tem conversão de moeda):
- http://localhost:8765/books/noconverter/{id-livro} (GET)

Deleta Livro:
- http://localhost:8765/ws/books/{id-livro} (DELETE)

&nbsp;

#### Currency-service

**OBS:** Esse endpoint não vai ser utilizado fora da API, mas poderia
 
Converte valor de uma moeda para a outra:
- http://localhost:8765/currency/{valor}/{source}/{target} (GET)

&nbsp;

#### Wishlist-service

Retorna a wishlist completa do usuário:
- http://localhost:8765/ws/wishlist/ (GET)

Retorna os livros da wishlist com paginação:
- http://localhost:8765/ws/wishlist/items?page=0&size=10&sort=id,asc&currency={moeda} (GET)

Verifica se um livro está na wishlist:
- http://localhost:8765/ws/wishlist/check/{{bookId}} (GET)

Adiciona um livro na wishlist:
- http://localhost:8765/ws/wishlist/items (POST)
  - Campos: bookId

Remove livro da wishlist pelo ID do item:
- http://localhost:8765/ws/wishlist/items/{itemID} (DELETE)

Remove livro da wishlist pelo ID do livro:
- http://localhost:8765/ws/wishlist/items/book/{bookID} (DELETE)

Remove todos os itens da wishlist:
- http://localhost:8765/ws/wishlist/clear (DELETE)

&nbsp;

#### Cart-service

Retorna o carrinho completo do usuário:
- http://localhost:8765/ws/cart?targetCurrency={moeda} (GET)

Adiciona um item ao carrinho:
- http://localhost:8765/ws/cart/items (POST)
  - Campos: bookId, quantity

Atualiza quantidade do item:
- http://localhost:8765/ws/cart/items/{itemID}?quantity={quantidade}

Remove item do carrinho:
- http://localhost:8765/ws/cart/items/{itemID}

Esvaziar carrinho:
- http://localhost:8765/ws/cart

&nbsp;

#### Order-service

Cadastra pedidos:
- http://localhost:8765/ws/orders (POST)
  - Campo: items
  - **OBS:** dentro de items tem um array de objetos e cada objeto é o bookId e a quantidade
  - Subcampos (campos dentro do objeto): bookId e quantity

Retorna pedidos de um usuário:
- http://localhost:8765/ws/orders/BRL (GET)

---

### 🔍 **Detalhamento**

**OBS:** Auth, user, book, order, wishlist e cart-service utilizam lançamento de exceções personalizadas, retornando um json quando acontece um erro

#### Auth-service

- É usado token JWT, retornando apenas quando o usuário faz login, para o acesso de rotas protegidas
- A senha é criptografada antes de ser persistida no banco de dados
- Email, password e type são registrados no banco de dados do auth-service
- Por padrão, o usuário ao se cadastrar é type 1, apenas se for admin que então o type é 0
- No cadastro do usuário, name, phoneNumber, cpf, dateOfBirth, userImageUrl, userGenreId e description são direcionados para user-service, onde as informações são verificadas e a possível persistência no banco de dados

&nbsp; 

#### User-service

- User-service concentra a maioria das informações sobre o usuário, como algumas informações de cadastro, informações de perfil e endereço

Tabela que relaciona o userGenreId (Id do gênero do usuário) com seu respectivo nome:

| userGenreId | genre                |
|:------------|:---------------------|
| 1           | Masculino            |
| 2           | Feminino             |
| 3           | Prefiro não Informar |

&nbsp;

#### Book-service

- Book-service concentra todas as informações sobre o livro
- Ao buscar por um livro, o book-service se comunica com o currency-service para obter a cotação da moeda correspondente

Tabela que relaciona o genreId (Id do gênero literário) com seu respectivo nome:

| genreId     | genre                |
|:------------|:---------------------|
| 1           | Acadêmicos           |
| 2           | Ação                 |
| 3           | Autoajuda            |
| 4           | Aventura             |
| 5           | Biografia            |
| 6           | Ciência              |
| 7           | Contos               |
| 8           | Crônicas             |
| 9           | Drama                |
| 10          | Fantasia             |
| 11          | Ficção               |
| 12          | Mistério             |
| 13          | Poesia               |
| 14          | Romance              |
| 15          | Suspense             |
| 16          | Terror               |

Tabela que relaciona o conditionId (Id da candição do livro) com seu respectivo nome:

| conditionId | condition            |
|:------------|:---------------------|
| 1           | Novo                 |
| 2           | Usado                |

Tabela que relaciona o languageId (Id da linguagem do livro) com seu respectivo nome:

| languageId  | language             |
|:------------|:---------------------|
| 1           | Português            |
| 2           | Inglês               |
| 3           | Espanhol             |

&nbsp;

#### Currency-service

- Reponsável por converter um valor de uma moeda para outra. Primeiramente, o currency-service tenta buscar no Banco Central, caso não consiga, ele utiliza as conversões registradas no banco de dados local

&nbsp;

#### Discovery-service

- Serviço de descoberta, é usado o Eureka para permitir que os microsserviços possam se registrar 

&nbsp;

#### Gateway-service

- O gateway controla as rotas para chegarem até os serviços. É ele, por exemplo, que vai deixar ou não o usuário acessar um serviço com uma rota 
protegida

&nbsp;

#### Config-service

- Serviço que permite obter informações sobre a aplicação. O actuator disponibiliza muitos endpoints que permitem monitoramento da API

&nbsp;

#### Greeting-service

- Apenas o microsserviço que utilizamos para relembrar conceitos da contrução de API usando Spring Boot

&nbsp;

#### Wishlist-service

- Cada usuário possui uma única wishlist

- A wishlist contém uma lista de WishlistItemEntity, cada uma representando um livro

- Cada item da wishlist armazena o bookId, os dados completos do livro obtidos do book-service, além do preço original e do preço convertido quando aplicado.

&nbsp;

#### Cart-service

- O carrinho contém uma lista de CartItemEntity, e cada item armazena o bookId, a quantidade selecionada (quantity), além dos valores calculados como price, convertedPrice e totalForItem.

&nbsp;

#### Order-service

- O order-service é responsável pelos pedidos já finalizados de um cliente. Nele, informações como o bookId, quantidade e método e pagamento são registrados

- O campo items tem um array de objetos, cada objeto seria o bookId e a quantidade. E também é necessário cadastrar o método do pagamento

Tabela que relaciona o paymentMethodId (Id do método de pagamento do pedido) com seu respectivo nome:

| paymentMethodId | method     |
|:----------------|:-----------|
| 1               | PIX        |
| 2               | Cartão     |
| 3               | Boleto     |

---

### 🛡️ **Restrições**

**OBS:** Nos endpoints PATCH não há necessidade de passar todos os parâmetros, apenas os que forem necessários para a mudança. Ao contrário do método POST, que via de regra os campos são obrigatórios. Os campos que não são obrigatórios nem mesmo no POST, serão sinalizados

#### Auth-service

- email: Tamanho máximo de 254 caracteres. Tem q ser um e-mail válido pela regex do @Email do spring validation e outra regex para o e-mail. Além disso, não é possível que mais de um usuário tenha o mesmo e-mail

- password: Tamanho mínimo de oito caracteres e máximo de 256 caracteres. Além de ser uma senha válida pelo regex que obriga a ter uma senha como uma letra maiúscula, uma letra minúscula, um dígito, um caracter especial e no mínimo oito caracteres.

&nbsp;

#### User-service

- name: Tamanho mínimo de três caracteres e máximo de 255 caracteres

- cpf: Tamanho fixo de 11 dígitos. É utilizado uma regex para o cpf e, mais importante, é válida matematicamente por um algoritmo. Além disso, não é possível que mais de um usuário tenha o mesmo cpf

- phoneNumber: Tamanho fixo de 11 dígitos

- dateOfBirth: A idade do usuário deve ser superior a 12 anos e não pode ultrapassar 120 anos

- userImageUrl: Tamanho máximo da url de 2048 caracteres (Não é obrigatório)

- userGenreId: Um, dois e três são os únicos valores suportados (Não é obrigatório)

- description: Tamanho máximo de 255 caracteres (Não é obrigatório)

- cep: Tamanho fixo de oito dígitos

- city: Tamanho mínimo de três caracteres e máximo de 36 caracteres

- state: Tamanho fixo de dois caracteres

- neighborhood: Tamanho máximo de 60 caracteres

- street: Tamanho máximo de 72 caracteres

- streetNumber: Tamanho máximo de 20 caracteres

- complement: Tamanho máximo de 255 caracteres

&nbsp;

#### Book-service

- imagesUrl: Tamanho mínimo de uma url para imagem e tamanho máximo de cinco urls de imagem. Não é possível que diferentes livros tenham a mesma url da imagem

- title: Tamanho máximo de 255 caracteres

- price: Valor mínimo de 10 e valor máximo de 50000 (a depender da moeda), além de ter no máximo duas casas decimais

- currency: Tamanho fixo de três caracteres

- numberOfPages: Número mínimo de 20 páginas e máximo de 10000 páginas

- genresId: Array de valores, sendo necessário no mínimo um gênero literário e no máximo cinco gêneros literários (itens do array). Dentro da lista os valores suportados são de um a 16 

- bookConditionId: Um e dois são os únicos valores suportados

- numberOfYears: Número mínimo de zero anos e número máximo de 120 anos

- isbn: Tamanho fixo de 13 dígitos. Não é possível que dois livros tenham o mesmo isbn

- bookLanguage: Um, dois e três são os únicos valores suportados

- publisher: Tamanho máximo de 255 caracteres

- stock: Valor mínimo de um e máximo de 100

- author: Tamanho máximo de 255 caracteres

- description: Tamanho máximo de 2000 caracteres

&nbsp;

#### Currency-service

- Tipos de moedas devem estar presentes na cotação do Banco Central ou estarem entre conversões disponíveis no banco de dados 

&nbsp;

#### Wishlist-service

- campos obrigatórios: bookId

- não é possível adicionar o mesmo livro mais de uma vez

- erro se tentar remover um item inexistente

- se tentar acessar detalhes de um livro e o book-service estiver offline retorna o item sem detalhes, mas não quebra a resposta

- a conversão de moeda exige moeda válida e book.price não nulo

- a wishlist sempre existe para o usuário mesmo vazia

&nbsp;

#### Cart-service

- campos obrigatórios: bookId e quantity

- quantity: mínimo 1, máximo 50

- não permite itens com bookId inexistente

- não permite quantidade negativa

- ao converter moeda: origem = moeda do livro, e destino = moeda da requisição

- se o currency-service falhar o item é retornado sem convertedPrice, mas não quebra o carrinho

&nbsp;

#### Order-service

- items: É necessário ter ao menos um item para fazer o pedido

  - bookId: É obrigatório o bookId
  - quantity: Valor mínimo de um e valor máximo de 50

- paymentMethodId: Um, dois e três são os únicos valores suportados