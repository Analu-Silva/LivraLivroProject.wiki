## ☕ **Backend**

Esta seção descreve o funcionamento do backend, incluindo a integração externa por meio de endpoints, detalhamento e restrições da API

### ⚙️ **Funcionamento Geral**

#### Microsserviços:

- Auth-service
- User-service
- Discovery-service
- Gateway-service
- Config-service
- Greeting-service
- Book-service
- Currency-service
- Wishlist-service
- Cart-service
- Order-service

#### Contexto Geral:

O sistema desenvolvido é uma API de um marketplace de livros

- O auth-service é responsável pela autenticação do usuário

- O user-service é responsável por lidar com informações do usuário exceto e-mail e senha

- O discovery-service é responsável pelo registro dos microsserviços utilizando o Eureka

- O gateway-service é responsável pela permissão do usuário para ou não rotas protegidas e o redirecionamento para o microsseriço desejado

- O config-service é responsável pela centralização de configurações

- O greeting-service foi um mini-projeto inicial para relembrarmos os conceitos da criação de um API Spring

- O book-service é responsável por lidar com as informações dos livros, tendo conversão de moeda pelo currency-service

- O currency-service é responsável pela conversão de moedas consultando a API do Banco Central e, caso não funcione, as conversões definidas no banco de dados do currency-service

- Sua parte Pedro

- Sua parte Pedro

- O order-service é responsável pelo registro dos pedidos já finalizados

---

### 🚪 **Endpoints**

#### 🪪 Auth-service

Cadastro:

- http://localhost:8765/auth/signup (POST)
  - Campos: name, email, password, phoneNumber, cpf e dateOfBirth

Login:

- http://localhost:8765/auth/signin (POST)
  - Campos: email e password

Atualiza credenciais:

- http://localhost:8765/ws/auth/credentials/{id usuário} (PATCH)
  - Campos: email e/ou password

Retorna email: 

- http://localhost:8765/ws/auth/{id usuário} (GET)

Deleta conta: 

- http://localhost:8765/ws/auth/deleteAccount/{id usuário} (DELETE)

&nbsp;

#### 👤 User-service

Cadastra endereço:

- http://localhost:8765/ws/profile/{id usuário}/address (POST)
  - Campos: cep, city, state, neighborhood(bairro), street, streetNumber(número da casa), complement

Atualiza endereço:

- http://localhost:8765/ws/profile/{id usuário}/address (PATCH)
  - Campos: cep e/ou city e/ou state e/ou neighborhood(bairro) e/ou street e/ou streetNumber(número da casa) e/ou complement

Retorna endereço:

- http://localhost:8765/ws/profile/{id usuário}/address (GET)

---

Atualiza (algumas) informações do cadastro:

- http://localhost:8765/ws/profile/{id usuário}/info (PATCH)
  - Campos: name e/ou phoneNumber e/ou dateOfBirth

Retorna (algumas) informações do cadastro:

- http://localhost:8765/ws/profile/{id usuário}/info (GET)

---

Cadastra Detalhes (informações do perfil):

- http://localhost:8765/ws/profile/{id usuário}/details (POST)
  - Campos: userImageUrl, userGenreId, description

Atualiza Detalhes (informações do perfil):

- http://localhost:8765/ws/profile/{id usuário}/details (PATCH)
  - Campos: userImageUrl e/ou userGenreId e/ou description

Retorna Detalhes (informações do perfil):

- http://localhost:8765/ws/profile/{id usuário}/details (GET)

---

Retorna lista de vendedores:

- http://localhost:8765/profile/sellers (GET)

&nbsp;

#### 📚 Book-service

&nbsp;

#### 🪙 Currency-service 

&nbsp;

#### 🎁 Wishlist-service (Sua parte Pedro)

&nbsp;

#### 🛒 Cart-service (Sua parte Pedro)

&nbsp;

#### 🧾 Order-service
--- 

### 🔍 **Detalhamento**

---

### 🛡️ **Restrições**