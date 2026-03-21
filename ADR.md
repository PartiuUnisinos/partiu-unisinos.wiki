# ADR (Architecture Decision Records)

## 📌 Sobre

Este documento reúne as principais decisões arquiteturais do projeto.

As decisões são registradas utilizando o formato **ADR (Architecture Decision Records)**, permitindo documentar o contexto, a decisão tomada, sua justificativa e suas consequências.

---

## 🧱 Estrutura de um ADR

Cada ADR segue o seguinte padrão:

- **Título** - nome dado para documentar a ADR
- **Contexto** – problema ou situação que motivou a decisão  
- **Decisão** – escolha realizada pelo time  
- **Justificativa** – razões que levaram à decisão  
- **Consequências** – impactos positivos e negativos  

---

## 📚 Lista de ADRs

- [ADR-001 – Uso de Monorepo](#adr-001--uso-de-monorepo)  
- [ADR-002 – Uso de React no Frontend](#adr-002--uso-de-react-no-frontend)  
- [ADR-003 – Uso de Node.js com Express no Backend](#adr-003--uso-de-nodejs-com-express-no-backend)  
- [ADR-004 – Validação de usuários por e-mail institucional](#adr-004--validação-de-usuários-por-e-mail-institucional)  

---

## 📄 ADR-001 – Uso de Monorepo

### Contexto
O projeto será desenvolvido por um time pequeno, com escopo acadêmico e foco em um MVP.

### Decisão
Utilizar um monorepo contendo frontend e backend no mesmo repositório.

### Justificativa
- Simplifica a organização e o versionamento  
- Facilita a integração entre frontend e backend  
- Reduz a complexidade para o time  

### Consequências

**Positivas:**
- Maior simplicidade no desenvolvimento  
- Melhor visibilidade do projeto  

**Negativas:**
- Menor separação entre aplicações  
- Pode dificultar a escalabilidade futura  

---

## 📄 ADR-002 – Uso de React no Frontend

### Contexto
O sistema precisa de uma interface web interativa para os usuários.

### Decisão
Utilizar React no desenvolvimento do frontend.

### Justificativa
- Permite a criação de interfaces dinâmicas e reativas  
- Facilita a componentização  
- Possui grande comunidade e ampla documentação  

### Consequências

**Positivas:**
- Melhor experiência do usuário  
- Reutilização de componentes  

**Negativas:**
- Curva de aprendizado inicial  

---

## 📄 ADR-003 – Uso de Node.js com Express no Backend

### Contexto
Há a necessidade de um backend simples para um MVP, considerando uma equipe reduzida.

### Decisão
Utilizar Node.js com Express.

### Justificativa
- Simples e rápido de desenvolver  
- Permite o uso da mesma linguagem do frontend  
- Facilita a criação de APIs REST  
- É open source e gratuito  

### Consequências

**Positivas:**
- Desenvolvimento mais ágil  
- Boa integração com o frontend em React  

**Negativas:**
- Menor estrutura nativa em comparação com frameworks mais robustos  

---

## 📄 ADR-004 – Validação de usuários por e-mail institucional

### Contexto
A plataforma deve ser restrita a estudantes da universidade.

### Decisão
Validar usuários por meio do domínio do e-mail institucional (ex: @edu.unisinos.br).

### Justificativa
- Solução simples e adequada para um MVP  
- Não exige integração com sistemas externos  
- Possui implementação rápida  

### Consequências

**Positivas:**
- Controle básico de acesso  
- Baixa complexidade técnica  

**Negativas:**
- Não garante a identidade real do usuário  
- Pode exigir melhorias futuras (como verificação por código)  