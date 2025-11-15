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

- O Gateway-service é responsável pela permissão do usuário para ou não rotas protegidas e o redirecionamento para o microsseriço desejado

- O config-service é responsável pela centralização de configurações

- O greeting-service foi um mini-projeto inicial para relembrarmos os conceitos da criação de um API Spring

- O book-service é responsável por lidar com as informações dos livros, tendo conversão de moeda pelo currency-service

- O currency-service é responsável pela conversão de moedas consultando a API do Banco Central e, caso não funcione, as conversões definidas no banco de dados do currency-service

- Sua parte Pedro

- Sua parte Pedro

- O order-service é responsável pelo registro dos pedidos já finalizados

### 🚪 **Endpoints**
- 

### 🔍 **Detalhamento**


### 🛡️ **Restrições**