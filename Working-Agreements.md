# Working Agreements

Para garantir uma boa organização e colaboração durante o desenvolvimento do projeto, o time de desenvolvedores definiu os seguintes acordos de trabalho.

## 🕒 Alinhamentos síncronos
O time realizará encontros síncronos quinzenais com o objetivo de alinhar o andamento do projeto e discutir decisões importantes. Essas reuniões terão duração aproximada de 30 minutos e serão utilizadas para acompanhar o progresso das tarefas, identificar e tratar possíveis bloqueios, revisar as prioridades definidas no roadmap e tomar decisões em conjunto. Além disso, caso surjam demandas específicas ou temas que exijam maior aprofundamento, poderão ser agendadas reuniões adicionais conforme a necessidade do time.

## 💬 Comunicação assíncrona
A comunicação assíncrona será adotada para facilitar a colaboração no dia a dia do time, permitindo maior flexibilidade na troca de informações. Para isso, será utilizado o WhatsApp como principal ferramenta de comunicação, sendo o canal utilizado para esclarecer dúvidas rápidas, compartilhar materiais relevantes, informar sobre o progresso das atividades e possíveis impedimentos, além de auxiliar na organização de reuniões.

Além disso, o GitHub será utilizado como meio formal de comunicação e documentação do projeto. As discussões técnicas, decisões relevantes, comentários em tarefas (Issues) e revisões de código (Pull Requests) serão registradas na plataforma, garantindo rastreabilidade e histórico das atividades desenvolvidas pelo time.

## 📋 Gestão de tarefas
A gestão de tarefas do projeto será realizada por meio do GitHub Projects, utilizando o modelo Kanban para organizar e acompanhar o fluxo de trabalho do time. As atividades serão estruturadas em um board com colunas que representam as etapas do desenvolvimento, permitindo maior visibilidade e controle do progresso.
As colunas do board serão organizadas da seguinte forma:
- Backlog: reúne todas as tarefas identificadas para o projeto, ainda não priorizadas ou prontas para execução
- To Do: contém as tarefas priorizadas e prontas para serem iniciadas
- In Progress: inclui as tarefas que estão atualmente em desenvolvimento
- In Testing: agrupa as tarefas que já foram implementadas e estão em fase de validação ou testes
- Done: representa as tarefas concluídas e validadas pelo time
As tarefas serão criadas como Issues no GitHub, contendo descrições claras e, sempre que possível, associadas às user stories do MVP. Cada Issue será atribuída a um ou mais membros do time, garantindo responsabilidade e acompanhamento ao longo do desenvolvimento.


## 🎯 Priorização
A priorização das tarefas será realizada com foco no desenvolvimento de um MVP, buscando entregar rapidamente as funcionalidades essenciais do produto. Serão considerados o valor direto para o usuário, o impacto na validação da solução e as dependências técnicas envolvidas.
Como o time utiliza o modelo Kanban, a priorização ocorre de forma contínua, com as tarefas sendo organizadas e refinadas no backlog e puxadas para desenvolvimento conforme a capacidade do time. Dessa forma, garante-se um fluxo constante de entregas, priorizando sempre aquilo que gera mais valor no curto prazo e contribui para a evolução incremental do produto.


## 📊 Métricas
A equipe acompanhará o progresso do trabalho por meio de métricas simples e alinhadas ao contexto de um MVP, permitindo visibilidade contínua da evolução do projeto. Serão consideradas principalmente a quantidade de tarefas concluídas, o número de tarefas em andamento e o tempo médio de conclusão, possibilitando identificar gargalos e oportunidades de melhoria no fluxo de trabalho.
O acompanhamento será realizado no GitHub Projects, utilizando diferentes visualizações para apoiar a gestão do trabalho. A visualização em formato Kanban permitirá acompanhar o fluxo das tarefas em tempo real, enquanto a visualização de roadmap será utilizada para relacionar as entregas com a linha do tempo do projeto. Dessa forma, o time consegue monitorar tanto o progresso operacional quanto a evolução das entregas em relação ao planejamento definido.

## 🧱 Arquitetura
A arquitetura do sistema será documentada com o objetivo de garantir clareza na organização técnica do projeto e alinhamento entre os membros do time. Para isso, será utilizado o modelo C4, contemplando os níveis de contexto, containers e componentes, permitindo diferentes visões do sistema conforme o nível de detalhe necessário.
Além disso, as principais decisões arquiteturais serão registradas por meio de ADRs (Architecture Decision Records), assegurando rastreabilidade, transparência e justificativa das escolhas realizadas ao longo do desenvolvimento.

## 🔖 Versionamento
A estratégia de versionamento do projeto seguirá o padrão Semantic Versioning (SemVer), utilizando o formato MAJOR.MINOR.PATCH para indicar a evolução do sistema ao longo do tempo. Esse modelo permite comunicar de forma clara o tipo de mudança realizada em cada versão.

Nesse contexto:
- MAJOR: alterações significativas e incompatíveis com versões anteriores
- MINOR: adição de novas funcionalidades mantendo compatibilidade
- PATCH: correções de bugs e pequenos ajustes

Além disso, as principais mudanças serão registradas no README do repositório, garantindo transparência e facilitando a consulta do histórico de evolução do projeto.

## 📚 Documentação
A documentação do projeto será centralizada na Wiki do GitHub, que servirá como principal fonte de referência para o time. Essa abordagem permite manter as informações organizadas e acessíveis de forma colaborativa.

Para complementar a documentação, o repositório contará com diretórios específicos, como:

- docs/: materiais técnicos e conteúdos de apoio
- adr/: registro das decisões arquiteturais (Architecture Decision Records)

Dessa forma, garante-se uma estrutura clara, organizada e de fácil manutenção, apoiando tanto o desenvolvimento quanto a evolução contínua do projeto.