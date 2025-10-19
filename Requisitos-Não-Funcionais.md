##  🧩 **Requisitos Não Funcionais**

Esta seção descreve os requisitos não funcionais do sistema, incluindo desempenho, segurança, escalabilidade e usabilidade.

### ⚡ **Performance**

O sistema deve apresentar tempos de resposta e desempenho adequados para garantir uma boa experiência do usuário.

- **Tempo de resposta da busca:** A pesquisa deve ser concluída em até 1,5 segundos (TR08).

- **Suporte simultâneo:** O sistema deve manter estabilidade com até 150 usuários conectados simultaneamente (TR10).

- **Benchmark de desempenho:** Durante os testes de carga, o sistema deve manter o tempo de resposta dentro do limite estabelecido, sem quedas de serviço.

---

### 🔒 **Segurança**

A segurança dos dados e das operações dos usuários é prioridade. As seguintes medidas devem ser implementadas:

- **Criptografia de senhas**: Todas as senhas devem ser armazenadas de forma criptografada, impedindo acesso direto no banco de dados (TR09).

- **Bloqueio de conteúdo explícito:** O sistema deve impedir o acesso a conteúdos inapropriados para menores de 12 anos, com opção configurável para usuários maiores (TR12).

- **Autenticação:** O login poderá ser realizado com credenciais próprias ou via Google/Facebook, garantindo métodos seguros de acesso (TR16).

---

### 🧱 **Escalabilidade**

O sistema foi projetado para lidar com aumento gradual de carga e usuários.

- A infraestrutura deve permitir expansão de capacidade para além de 150 usuários simultâneos, mantendo estabilidade.

- O backend deve ser modular, facilitando o balanceamento de carga e a adição de novos serviços futuramente.

- As rotas e endpoints devem seguir boas práticas RESTful para otimizar desempenho e manutenção.

---

### 💡 **Usabilidade**

A experiência do usuário é otimizada através de um design responsivo e intuitivo.

- **Interface responsiva:** O layout deve se adaptar corretamente a telas pequenas, como smartphones e tablets (TR11).

- **Facilidade de uso:** As funcionalidades devem ser acessíveis de forma simples e clara, com mensagens de confirmação e feedback ao usuário.

- **Acessibilidade:** Deve haver contraste adequado de cores, fontes legíveis e navegação intuitiva.

---

### 📈 **Resumo dos Requisitos Não Funcionais**

| Código | Tipo | Descrição | Prioridade | Resultado Esperado |
|:------:|:--------------:|:---------------------------------------------|:-------------:|:-------------------------------------------------------------|
| TR08 | Não Funcional | Resposta de busca em até 1,5s | Média | Pesquisa concluída em até 1,5 segundos |
| TR09 | Não Funcional | Criptografar senhas | Alta | Senhas não visíveis no banco de dados |
| TR10 | Não Funcional | Suportar 150 usuários simultâneos | Média | Sistema estável com carga de 150 conexões |
| TR11 | Não Funcional | Responsivo para mobile | Alta | Layout adaptado a telas pequenas |
| TR12 | Não Funcional | Bloqueio de conteúdo explícito | Alta | Conteúdo bloqueado para menores de 12 anos |