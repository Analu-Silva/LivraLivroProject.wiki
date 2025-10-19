## 🧪 Testes e Garantia de Qualidade

Os testes realizados no projeto **LivraLivro** têm como objetivo assegurar a funcionalidade correta dos componentes, a integração entre as camadas e a estabilidade do sistema em diferentes cenários de uso. As etapas de qualidade foram aplicadas de acordo com o estágio de desenvolvimento, contemplando os seguintes níveis:

&nbsp;

***


## ✅ Testes Unitários
Os testes unitários foram realizados manualmente durante o desenvolvimento de cada funcionalidade.  
O foco foi validar isoladamente pequenas partes do sistema, garantindo que cada função, método ou componente tivesse o comportamento esperado antes de ser integrado ao restante do projeto.

&nbsp;
***

## 🔗 Testes de Integração
Com o objetivo de verificar a comunicação e interação entre os módulos da aplicação, foram feitos testes manuais de integração.  
Nessa etapa, validou-se o fluxo completo entre **frontend**, **backend** e **API**, assegurando que os dados fossem enviados, recebidos e processados corretamente dentro do contexto do sistema.

&nbsp;
***

## 📊 Cobertura de Testes
Como os testes foram realizados de forma manual, não foi gerada uma métrica automatizada de cobertura de código.  
Futuramente, pretende-se implementar ferramentas como:
- **Jest** (para frontend),
- **JUnit** (para backend),
- **Cypress** (para testes fim a fim),

a fim de obter uma cobertura automatizada mais precisa.

&nbsp;
***

## ⚙️ Testes de Stress
Para avaliar o comportamento do sistema em situações de alta demanda, foi criado um cenário onde múltiplos usuários acessariam a aplicação simultaneamente.  
Esse teste teve como finalidade analisar:
- Estabilidade do sistema;
- Tempo de resposta;
- Resiliência sob sobrecarga.

&nbsp;
***

## 📌 Futuras Melhorias
Nas próximas fases do projeto, está previsto:
- ✅ Adoção de testes automatizados (Jest, JUnit, Cypress);  
- ✅ Geração de relatórios de cobertura de código;  
- ✅ Uso de ferramentas como **Locust** ou **JMeter** para testes de carga;  
- ✅ Implementação de rotinas automáticas via **CI/CD**.


