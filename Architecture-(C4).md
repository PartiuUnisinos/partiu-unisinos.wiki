# Architecture (C4)

## 📌 Visão Geral

A arquitetura da plataforma foi definida com foco em um **MVP**, priorizando simplicidade, rapidez no desenvolvimento e facilidade de evolução.

O sistema segue uma estrutura em **monorepo**, contendo frontend e backend no mesmo repositório, e utiliza tecnologias modernas amplamente adotadas no mercado.

---

## 🧩 Nível 1 – Contexto

A plataforma conecta estudantes da Unisinos que desejam oferecer ou solicitar caronas para o campus.

### Usuários
- **Estudante (Motorista)** – oferece caronas  
- **Estudante (Passageiro)** – busca e solicita caronas  

### Sistemas externos
- **API de Mapas** – utilizada para rotas e localização  

### Regras importantes
- A plataforma é restrita a estudantes com e-mail institucional  
- A validação é feita por verificação de domínio (ex: @edu.unisinos.br)  

<img width="581" height="251" alt="nivel1" src="https://github.com/user-attachments/assets/ac73688a-6215-4486-9633-ff93fa1db295" />

---

## 🧱 Nível 2 – Containers

A aplicação é composta pelos seguintes containers:

### 🌐 Frontend (Web – React)
Interface da aplicação, responsável pela interação com o usuário.

Responsável por:
- cadastro e login  
- visualização de caronas  
- criação e solicitação de caronas  

<img width="641" height="401" alt="nivel2" src="https://github.com/user-attachments/assets/08bdbc9f-11e3-4180-bf93-894f0cf5db65" />

---

### ⚙️ Backend (API – Node.js + Express)
Responsável pela lógica de negócio e processamento das requisições.

Responsável por:
- autenticação de usuários  
- validação de e-mail institucional  
- gerenciamento de usuários  
- gerenciamento de caronas  
- integração com serviços externos  

---

### 🗄️ Banco de Dados (PostgreSQL)
Responsável pelo armazenamento persistente dos dados.

Armazena:
- usuários  
- caronas  
- avaliações  

---

### 🌍 API de Mapas (externo)
Utilizada para:
- cálculo de rotas  
- apoio na localização  

---

## 🔧 Nível 3 – Componentes (Backend)

O backend é organizado em módulos simples, alinhados com o escopo de um MVP.

### Componentes principais

- **Auth Module**  
  Responsável pela autenticação e validação de e-mail institucional  

- **User Module**  
  Gerencia os dados dos usuários  

- **Ride Module**  
  Responsável pela criação, busca e gestão de caronas  

- **Integration Module (Maps)**  
  Responsável pela comunicação com a API de mapas  

<img width="710" height="451" alt="nivel3" src="https://github.com/user-attachments/assets/a73909ec-7d31-4c08-b67e-752f28860b8d" />

---

## 🔗 Relação com ADRs

As decisões arquiteturais do sistema estão documentadas na página de ADRs (Architecture Decision Records), onde são descritos o contexto, as decisões tomadas, suas justificativas e consequências, garantindo rastreabilidade e alinhamento técnico ao longo do projeto.
[Verificar ADRs](https://github.com/PartiuUnisinos/partiu-unisinos/wiki/ADR)

---

## 🚀 Evoluções futuras

Com o crescimento do sistema, a arquitetura pode evoluir para:

- separação em múltiplos serviços (microservices)  
- autenticação mais robusta (ex: OAuth)  
- sistema de notificações em tempo real  
- melhorias em escalabilidade e segurança  