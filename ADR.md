# ADR (Architecture Decision Records)

## 📌 Sobre

Este documento reúne as principais decisões arquiteturais do projeto.

As decisões são registradas utilizando o formato **ADR (Architecture Decision Records)**, permitindo documentar o contexto, a decisão tomada, sua justificativa e suas consequências.

---

## 🧱 Estrutura de ADR

Cada ADR segue o seguinte padrão:

- **Título** - nome dado para documentar a ADR
- **Contexto** – problema ou situação que motivou a decisão  
- **Decisão** – escolha realizada pelo time  
- **Justificativa** – razões que levaram à decisão  
- **Consequências** – impactos positivos e negativos  

---

## 📚 Lista de ADRs

- [ADR-001 - Uso de Monorepo](#-adr-001---uso-de-monorepo)  
- [ADR-002 - Uso de React no Frontend](#-adr-002---uso-de-react-no-frontend)  
- [ADR-003 - Uso de Node.js com Express no Backend](#-adr-003---uso-de-nodejs-com-express-no-backend)  
- [ADR-004 - Validação de usuários por e-mail institucional](#-adr-004---validacao-de-usuarios-por-e-mail-institucional)  
- [ADR-005 - Uso de PostgreSQL como banco de dados](#-adr-005---uso-de-postgresql-como-banco-de-dados)

---

## 📄 ADR-001 - Uso de Monorepo

### Contexto
O projeto será desenvolvido por um time pequeno, com escopo acadêmico e foco em um MVP.

### Decisão
Utilizar um monorepo contendo frontend e backend no mesmo repositório.

### Justificativa
A adoção de um monorepo simplifica a organização e o versionamento do projeto, além de facilitar a integração entre frontend e backend. Essa abordagem também reduz a complexidade geral para o time, tornando o desenvolvimento mais acessível e eficiente no contexto de uma equipe pequena.

### Consequências
Como aspectos positivos, há maior simplicidade no desenvolvimento e melhor visibilidade do projeto como um todo. Por outro lado, como aspecto negativo, há menor separação entre as aplicações, o que pode dificultar a escalabilidade em cenários futuros.

---

## 📄 ADR-002 - Uso de React no Frontend

### Contexto
O sistema precisa de uma interface web interativa para os usuários.

### Decisão
Utilizar React no desenvolvimento do frontend.

### Justificativa
O uso de React permite a criação de interfaces dinâmicas e reativas, além de facilitar a componentização da aplicação. Outro fator relevante é a existência de uma grande comunidade e ampla documentação, o que contribui para o desenvolvimento e manutenção do sistema.

### Consequências
Como resultados positivos, espera-se uma melhor experiência do usuário e maior reutilização de componentes. Como ponto negativo, destaca-se a existência de uma curva de aprendizado inicial para o uso da tecnologia.


---

## 📄 ADR-003 - Uso de Node.js com Express no Backend

### Contexto
Há a necessidade de um backend simples para um MVP, considerando uma equipe reduzida.

### Decisão
Utilizar Node.js com Express.

### Justificativa
Essa escolha se deve à simplicidade e rapidez de desenvolvimento proporcionadas pela tecnologia, além da possibilidade de utilizar a mesma linguagem do frontend. Também facilita a criação de APIs REST e conta com o fato de ser uma solução open source e gratuita.

### Consequências
Como benefícios, há maior agilidade no desenvolvimento e boa integração com o frontend em React. Como limitação, destaca-se a menor estrutura nativa quando comparado a frameworks mais robustos.

---

## 📄 ADR-004 - Validação de usuários por e-mail institucional

### Contexto
A plataforma deve ser restrita a estudantes da universidade.

### Decisão
Validar usuários por meio do domínio do e-mail institucional (ex: @edu.unisinos.br).

### Justificativa
Trata-se de uma solução simples e adequada para o contexto de um MVP, que não exige integração com sistemas externos e possui implementação rápida, permitindo validar o acesso de forma eficiente sem aumentar a complexidade do sistema.

### Consequências
Como pontos positivos, há um controle básico de acesso e baixa complexidade técnica. Como pontos negativos, essa abordagem não garante a identidade real do usuário e pode exigir melhorias futuras, como a implementação de verificação por código.

---

## 📄 ADR-005 - Uso de PostgreSQL como banco de dados

### Contexto
O sistema necessita de um banco de dados para armazenar informações como usuários, caronas e avaliações.

### Decisão
Utilizar PostgreSQL como banco de dados relacional da aplicação.

### Justificativa
O PostgreSQL é uma solução open source, gratuita e amplamente utilizada, além de oferecer um modelo relacional adequado para a organização dos dados do sistema.

### Consequências
Como pontos positivos, há confiabilidade no armazenamento dos dados e boa aderência a modelos relacionais. Como ponto negativo, pode apresentar uma complexidade inicial maior em comparação com soluções mais simples.