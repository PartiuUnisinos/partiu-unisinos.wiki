# Product Roadmap

## 📌 Visão Geral

O roadmap do produto está organizado em três etapas principais:

1. **Validação da ideia** – compreender o interesse dos estudantes e mapear padrões de deslocamento.  
2. **Desenvolvimento do MVP** – construir uma versão inicial com funcionalidades essenciais.  
3. **Expansão e melhorias** – evoluir a plataforma com foco em segurança e experiência do usuário.  

## 1️⃣ Validação da Ideia

**Objetivo de negócio:**  
Compreender a real necessidade dos estudantes e validar a proposta da solução.

### O que será realizado
- Aplicação de pesquisas com estudantes sobre deslocamento até a faculdade  
- Levantamento da quantidade de alunos que oferecem ou necessitam de carona  
- Identificação dos principais horários de entrada e saída  

### Justificativa
Essa etapa permite entender o cenário atual e confirmar se há demanda suficiente para o desenvolvimento da plataforma.

### Riscos e dependências
- Baixa adesão às pesquisas  
- Informações inconsistentes ou insuficientes  
- Dependência de apoio institucional para alcançar os alunos  

---

## 2️⃣ Desenvolvimento do MVP

**Objetivo de negócio:**  
Disponibilizar uma primeira versão funcional da plataforma.

### O que será realizado
- Implementação de cadastro com e-mail institucional  
- Funcionalidade para oferecer e solicitar caronas  
- Busca por trajetos e horários  
- Interface simples e intuitiva  

### Justificativa
O MVP possibilita testar a solução na prática e observar o comportamento dos usuários.

### Riscos e dependências
- Dificuldades técnicas durante o desenvolvimento  
- Baixa oferta de caronas por parte dos usuários  
- Dependência da capacidade técnica do time  

---

## 3️⃣ Expansão e Melhorias

**Objetivo de negócio:**  
Aumentar a confiança dos usuários e ampliar o uso da plataforma.

### O que será realizado
- Sistema de avaliações entre usuários  
- Mecanismos de verificação de identidade  
- Notificações sobre caronas disponíveis  
- Ajustes na experiência do usuário  

### Justificativa
Essas melhorias tornam o uso mais seguro e incentivam a adesão contínua dos estudantes.

### Riscos e dependências
- Questões relacionadas à segurança entre usuários  
- Necessidade de integração com sistemas externos  
- Demanda por manutenção e suporte contínuo  

---

## 🧑‍💻 User Stories (MVP)

### 🚗 US-001 – Cadastro de carona

**Como** aluno motorista,  
**quero** cadastrar minha rota e horário,  
**para** encontrar colegas que precisem de carona e dividir custos.

---

### 👤 Persona
Aluno motorista que deseja reduzir custos e/ou ter companhia no trajeto até a universidade.

---

### 🎯 Valor de negócio
Permitir a criação de caronas, viabilizando a funcionalidade central da plataforma.

---

### ✅ Critérios de Aceite

- O sistema deve permitir apenas usuários autenticados com e-mail institucional (@unisinos.br ou @edu.unisinos.br)  
- O usuário deve informar:
  - ponto de partida  
  - destino (campus)  
  - horário de saída  
  - número de vagas disponíveis  
- A carona cadastrada deve aparecer para outros usuários na busca  
- O sistema deve exibir confirmação após o cadastro  

---

### 🏁 Definition of Done

- Funcionalidade implementada no frontend e backend  
- Dados persistidos no banco de dados  
- Validações aplicadas corretamente  
- Testada manualmente pelo time  