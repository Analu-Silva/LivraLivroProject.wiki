# **Arquitetura do Sistema 📐**

## **🗂️ Diagrama de Arquitetura**

O LivraLivro utiliza uma arquitetura baseada em **microserviços**, permitindo que cada parte do sistema funcione de forma independente.
O **frontend (app mobile)** se comunica **somente** com o **API Gateway**, que redireciona as requisições para os microserviços corretos.

### **Componentes Principais:**

📱 Frontend (React Native)

🚪 API Gateway

🔧 Microserviços em Java/Spring Boot

🗄️ Banco de Dados

---

## **🧩 Componentes do Sistema**

### 📱 **Frontend – App Mobile (React Native)**

Responsável pela interação do usuário.
As principais telas incluem:

🏠 HomeScreen

📚 BookScreen

🛒 CartScreen

💳 CheckoutScreen

⭐ FavScreen

🧾 MyOrdersScreen

💼 MySellsScreen

➕ AddSaleScreen

👤 ProfileCreationScreen

⚙️ SettingsScreen

🏷️ MenuScreen

🚀 StartScreen

📘 PreHomeScreen

📲 LoginScreen / RegisterScreen

O app envia requisições HTTP para o backend utilizando a **Fetch API**, sempre através do **API Gateway**.

---

## 🖥️ **Backend – Microserviços (Java + Spring Boot)**

Cada pasta representa um microserviço independente, com responsabilidade própria.

### 🔐 **auth-service**

* Login e registro
* Autenticação
* Geração e validação de tokens JWT

### 👤 **user-service**

* Dados do usuário
* Endereços
* Atualização de perfil

### 📚 **book-service**

* Cadastro de livros
* Consulta
* Categorias
* Disponibilidade

### 🛒 **cart-service**

* Itens adicionados ao carrinho
* Atualização
* Remoção

### 🧾 **order-service**

* Criação de pedidos
* Histórico de compras e vendas
* Lógica de retirada nas bibliotecas parceiras

### ⭐ **wishlist-service**

* Favoritar e desfavoritar livros
* Visualização da lista de desejos

### 💱 **currency-service**

* Conversão e manipulação de valores (quando necessário)

### ⚙️ **config-service**

* Configurações centralizadas dos microserviços (Spring Cloud Config)

### 🔍 **discovery-service**

* Registro automático dos serviços via **Eureka**
* Descoberta dinâmica dos micros

### 🚪 **gateway-service**

* Roteamento
* Segurança
* Ponto único de entrada do sistema

### 📊 **monitoring**

* Logs
* Métricas
* Observabilidade

---

## **🛠️ Tecnologias Utilizadas**

### **Frontend**

⚛️ React Native

🟦 JavaScript

🚀 Expo

🌐 Fetch API

🎯 Context API / React Hooks

### **Backend**

☕ Java 17+

🌱 Spring Boot

☁️ Spring Cloud (Eureka, Gateway, Config)

🔌 APIs REST

### **Banco de Dados**

🐘 PostgreSQL

Cada microserviço pode possuir seu próprio banco de dados (padrão de **microservices**).
