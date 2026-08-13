<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Projeto THAF — CentroWEG | Turma: MA-78</h1>
<p><strong>Equipe:</strong></p>
<ul>
<li>Ana Clara Rodrigues Abreu</li>
<li>Felipe Marinho de Andrade</li>
<li>Henrique Miguel Deschamps Dahmer</li>
<li>Tauani Krieser Rockenbach</li>
</ul>
<p><strong>Local/Ano:</strong> Jaraguá do Sul, 2025</p>
<hr>
<h2>Sumário</h2>
<ol>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#1-contexto">Contexto</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#2-objetivos">Objetivos</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#3-escopo">Escopo</a>
<ul>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#31-tecnologias-utilizadas">3.1 Tecnologias Utilizadas</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#32-vis%C3%A3o-geral-da-solu%C3%A7%C3%A3o">3.2 Visão Geral da Solução</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#33-requisitos">3.3 Requisitos</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#4-cronograma">Cronograma</a>
<ul>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#41-divis%C3%A3o-de-tarefas">4.1 Divisão de Tarefas</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#42-riscos-e-plano-de-mitiga%C3%A7%C3%A3o">4.2 Riscos e Plano de Mitigação</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#43-diagrama%C3%A7%C3%A3o-e-artefatos-do-projeto">4.3 Diagramação e Artefatos do Projeto</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#5-crit%C3%A9rios-de-aceite">Critérios de Aceite</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#6-documenta%C3%A7%C3%A3o-de-apoio-e-guia-de-deploy">Documentação de Apoio e Guia de Deploy</a>
<ul>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#61-pr%C3%A9-requisitos-de-sistema">6.1 Pré-requisitos de Sistema</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#62-instala%C3%A7%C3%A3o-e-configura%C3%A7%C3%A3o-do-ambiente-local">6.2 Instalação e Configuração do Ambiente Local</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#63-configura%C3%A7%C3%A3o-do-banco-de-dados-aiven--mysql">6.3 Configuração do Banco de Dados (Aiven / MySQL)</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#64-execu%C3%A7%C3%A3o-da-aplica%C3%A7%C3%A3o-e-dashboard">6.4 Execução da Aplicação e Dashboard</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#65-instru%C3%A7%C3%B5es-de-deploy-em-produ%C3%A7%C3%A3o">6.5 Instruções de Deploy em Produção</a></li>
</ul>
</li>
</ol>
<hr>
<h2>1. Contexto</h2>
<p>O projeto THAF nasce da constatação de que a empresa não possui um software dedicado à gestão de manutenção mecânica. Atualmente, os processos de abertura, execução e fechamento de ordens de serviço são realizados exclusivamente em meio físico (papel), o que gera gargalos de comunicação entre a gestão e os técnicos e compromete a rastreabilidade das intervenções. Esse cenário afeta diretamente os setores de manutenção e gestão da indústria.</p>
<p><strong>Stakeholders identificados:</strong></p>

Stakeholder | Papel | Dor / Necessidade
-- | -- | --
Cléber | Gerente do setor mecânico | Lida com planilhas manuais e sistemas desatualizados que causam perda de histórico dos equipamentos, impedindo a manutenção preditiva
Isabela | Diretora do setor mecânico | Teme a recorrência de falhas críticas e acidentes; necessita de interface visual com indicadores gráficos para embasar decisões
Júlio | Auxiliar de montagem | Sofre com atrasos decorrentes de manutenções mal executadas, consequência da falta de controle sistêmico sobre histórico e planejamento das OS


<h3>4.3 Diagramação e Artefatos do Projeto</h3>
<p>Artefatos visuais elaborados para subsidiar a análise de qualidade, a modelagem estática do sistema e a validação do fluxo de navegação.</p>
<h4>4.3.1 Diagrama de Ishikawa (Causa e Efeito)</h4>
<p>Ferramenta visual de gestão da qualidade concebida por Kaoru Ishikawa, utilizada para mapear e categorizar sistematicamente as causas potenciais de um problema (efeito), permitindo análise investigativa direcionada à causa-raiz.</p>
<p><strong>Categorias mapeadas:</strong> Métodos, Mão de Obra, Máquinas, Materiais, Medição, Meio Ambiente — todas convergindo para o problema central: <em>falta de um sistema de gestão de manutenção mecânica</em>.</p>
<h4>4.3.2 Diagrama de Objetos (UML)</h4>
<p>Fornece uma representação estática (<em>snapshot</em>) do estado do sistema em um momento específico da execução, exibindo instâncias concretas das classes, valores de atributos e vínculos estruturais. Fundamental para validar a coerência de diagramas de classes complexos.</p>
<p>🔗 <a href="https://excalidraw.com/#room=10b45dbc7c861fda7f5a,OkXb1mWCkzV_1baXcQvNeQ">Diagrama de Objetos — Excalidraw</a></p>
<h4>4.3.3 Protótipo de Média Fidelidade</h4>
<p>Representação digital intermediária da interface do produto, focada no alinhamento da arquitetura da informação, hierarquia visual e validação do fluxo de navegação. Emprega componentes estruturais reais, mas omite propositalmente detalhes estéticos finais (paletas de cores, tipografias, ilustrações complexas), mantendo o foco em usabilidade e funcionalidade.</p>
<p>🔗 <a href="https://excalidraw.com/#room=cb8e5eb717ff3141d141,WJoWlhy_u9gksVjyEbD2-g">Protótipo de Média Fidelidade — Excalidraw</a></p>
<h4>4.3.4 Diagrama de Classes (UML)</h4>
<p>Representa a estrutura estática fundamental do sistema, mapeando a arquitetura do modelo de domínio e as regras de negócio: classes, atributos, métodos e relacionamentos estruturais (associações, agregações, composições, heranças) com suas multiplicidades. Base teórica para a implementação orientada a objetos e para a modelagem do banco de dados.</p>
<p>🔗 <a href="https://excalidraw.com/#room=10b45dbc7c861fda7f5a,OkXb1mWCkzV_1baXcQvNeQ">Diagrama de Classes — Excalidraw</a></p>
<h4>4.3.5 Diagrama de Casos de Uso (UML)</h4>
<p>Visão comportamental de alto nível da aplicação, explicitando limites do sistema e interações entre atores (usuários finais, administradores, sistemas externos) e os serviços oferecidos. Inclui relacionamentos <code>&lt;&lt;include&gt;&gt;</code>, <code>&lt;&lt;extend&gt;&gt;</code> e generalização.</p>
<p>🔗 <a href="https://excalidraw.com/#room=6404293f1d1b0010bfbc,tn7N8GG5m_aHtdHlhNI60Q">Diagrama de Casos de Uso — Excalidraw</a></p>
<h4>4.3.6 Diagrama de Atividades (UML)</h4>
<p>Modela o fluxo de trabalho (<em>workflow</em>) e a lógica sequencial de processos/algoritmos: encadeamento de etapas, pontos de decisão condicional, execução paralela de tarefas e transições de estado. Uso de raias de responsabilidade (<em>swimlanes</em>) para segmentar o fluxo entre atores/componentes.</p>
<p>🔗 <a href="https://excalidraw.com/#room=SEU_LINK_AQUI">Diagrama de Atividades — Excalidraw</a></p>
<blockquote>
<p>⚠️ <strong>Nota:</strong> o link acima parece ser um placeholder (<code>SEU_LINK_AQUI</code>) no documento original — atualizar com a URL real do Excalidraw.</p>
</blockquote>
<h4>4.3.7 Estrutura Analítica do Projeto (EAP)</h4>
<p>Fundamentada no Guia PMBOK, a EAP (<em>Work Breakdown Structure</em> — WBS) consiste na decomposição hierárquica e orientada às entregas do escopo total do projeto, do nível macro até os pacotes de trabalho (<em>work packages</em>). Estabelece a linha de base do escopo (<em>scope baseline</em>) e evita o desvio de escopo (<em>scope creep</em>).</p>
<p>🔗 <a href="https://excalidraw.com/#room=e1807907b3eb6a95f42c,EO2tAbCB8kyBMh_n50OSug">EAP — Excalidraw</a></p>
<h4>4.3.8 Diagrama de Sequência (UML)</h4>
<p>Descreve a troca de mensagens entre objetos e componentes do sistema ao longo de uma linha do tempo cronológica, mapeando linhas de vida (<em>lifelines</em>), focos de controle e tipos de mensagens (síncronas, assíncronas, de retorno). Fundamental para detalhar a arquitetura interna e validar a comunicação entre camadas (interface, regras de negócio, persistência).</p>
<p>🔗 <a href="https://excalidraw.com/#room=c975ecc84a88ec8d0d88,_JlefqJMuvRkDK0SGL9wsQ">Diagrama de Sequência — Excalidraw</a></p>
<hr>
<h2>5. Critérios de Aceite</h2>
<p><strong>Hipótese central a ser validada:</strong> o sistema torna o processo de manutenção mais rápido e organizado em comparação ao controle em papel.</p>
<p>A validação ocorrerá por meio de testes conduzidos pelo setor de manutenção em conjunto com a gestão, com expectativa de feedback positivo quanto à lógica de dados desenvolvida e à proposta de navegação dos menus, assegurando que os requisitos da fase de protótipo tenham sido plenamente atendidos.</p>
<p><strong>Bateria de testes prevista:</strong></p>
<ul>
<li>Testes funcionais fim a fim</li>
<li>Integração entre banco de dados e nuvem</li>
<li>Resiliência e tolerância a falhas</li>
<li>Validação e precisão de dashboards</li>
<li>Desempenho e carga</li>
<li>Segurança e controle de acesso</li>
<li>Compatibilidade e responsividade de interface</li>
<li>Concorrência de dados</li>
<li>Backup e recuperação de desastres</li>
<li>Usabilidade e acessibilidade</li>
</ul>
<hr>
<h2>6. Documentação de Apoio e Guia de Deploy</h2>
<p>Diretrizes técnicas e procedimentos operacionais para configuração do ambiente de desenvolvimento, instalação de dependências, integração com o banco de dados remoto e execução da aplicação THAF em ambientes de desenvolvimento e produção.</p>
<h3>6.1 Pré-requisitos de Sistema</h3>
<ol>
<li><strong>Python 3.10 ou superior</strong> — ambiente de execução principal.</li>
<li><strong>Git</strong> — controle de versão para clonagem do repositório.</li>
<li><strong>Acesso à Internet / Conexão SGBD</strong> — permissão de tráfego de saída na porta correspondente para comunicação com a instância MySQL hospedada na nuvem (Aiven).</li>
<li><strong>Navegador Web</strong> — Google Chrome, Mozilla Firefox ou Microsoft Edge atualizados, para renderização da interface Streamlit.</li>
</ol>
<h3>6.2 Instalação e Configuração do Ambiente Local</h3>
<p><strong>Passo 1 — Clonar o repositório Git</strong></p>
<p>Faça o download do código-fonte armazenado no repositório oficial do projeto no GitHub.</p>
<p><strong>Passo 2 — Configurar o ambiente virtual (venv)</strong></p>
<p>Recomenda-se a isolação das bibliotecas e pacotes do Python por meio de um ambiente virtual:</p>
<p><em>No Windows (DOS):</em></p>
<pre><code class="language-bat">python -m venv venv
.\venv\Scripts\activate
</code></pre>
<p><em>No Linux / macOS (Bash):</em></p>
<pre><code class="language-bash">python3 -m venv venv
source venv/bin/activate
</code></pre>
<p><strong>Passo 3 — Instalação das dependências</strong></p>
<p>Instale todos os módulos do Python descritos no arquivo de especificação do projeto (<code>requirements.txt</code>):</p>
<pre><code class="language-bash">pip install --upgrade pip
pip install -r requirements.txt
</code></pre>
<h3>6.3 Configuração do Banco de Dados (Aiven / MySQL)</h3>
<p><strong>Arquivo de variáveis de ambiente (<code>.env</code>)</strong></p>
<p>Crie um arquivo <code>.env</code> na raiz do projeto (utilizando o modelo <code>.env.example</code>) para armazenar as credenciais de conexão do SGBD remoto da Aiven, sem expor senhas no código-fonte:</p>
<pre><code class="language-env">DB_HOST=mysql-thaf-instancia.aivencloud.com
DB_PORT=25732
DB_USER=seu_usuario
DB_PASSWORD=sua_senha_segura
DB_NAME=thaf_db
</code></pre>
<p><strong>Inicialização do schema SQL</strong></p>
<p>Caso o banco na nuvem ainda não possua a estrutura criada, execute o script de DDL (<code>schema.sql</code>) localizado na pasta <code>database/</code> para geração automatizada das tabelas, chaves estrangeiras, restrições <code>CHECK</code> e índices.</p>
<h3>6.4 Execução da Aplicação e Dashboard</h3>
<p>Para inicializar a interface visual do sistema desenvolvida em Streamlit, execute no terminal:</p>
<pre><code class="language-bash">streamlit run app.py
</code></pre>
<h3>6.5 Instruções de Deploy em Produção</h3>
<ul>
<li><strong>Hospedagem da Interface:</strong> a aplicação desenvolvida em Streamlit pode ser publicada em serviços PaaS como Streamlit Community Cloud, Render ou AWS, associando o repositório do GitHub para compilação automatizada a cada novo <em>commit</em>.</li>
<li><strong>Gestão de Segredos (<em>Secrets</em>):</strong> em ambiente produtivo, as variáveis do arquivo <code>.env</code> (credenciais da Aiven) devem ser cadastradas diretamente nos <em>Secrets</em> da plataforma de hospedagem, garantindo a criptografia e a conformidade com as regras de segurança e privacidade dos dados.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Projeto THAF — CentroWEG | Turma: MA-78

**Equipe:**
- Ana Clara Rodrigues Abreu
- Felipe Marinho de Andrade
- Henrique Miguel Deschamps Dahmer
- Tauani Krieser Rockenbach

**Local/Ano:** Jaraguá do Sul, 2025

---

## Sumário

1. [[Contexto](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#1-contexto)](#1-contexto)
2. [[Objetivos](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#2-objetivos)](#2-objetivos)
3. [[Escopo](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#3-escopo)](#3-escopo)
   - [[3.1 Tecnologias Utilizadas](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#31-tecnologias-utilizadas)](#31-tecnologias-utilizadas)
   - [[3.2 Visão Geral da Solução](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#32-vis%C3%A3o-geral-da-solu%C3%A7%C3%A3o)](#32-visão-geral-da-solução)
   - [[3.3 Requisitos](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#33-requisitos)](#33-requisitos)
4. [[Cronograma](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#4-cronograma)](#4-cronograma)
   - [[4.1 Divisão de Tarefas](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#41-divis%C3%A3o-de-tarefas)](#41-divisão-de-tarefas)
   - [[4.2 Riscos e Plano de Mitigação](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#42-riscos-e-plano-de-mitiga%C3%A7%C3%A3o)](#42-riscos-e-plano-de-mitigação)
   - [[4.3 Diagramação e Artefatos do Projeto](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#43-diagrama%C3%A7%C3%A3o-e-artefatos-do-projeto)](#43-diagramação-e-artefatos-do-projeto)
5. [[Critérios de Aceite](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#5-crit%C3%A9rios-de-aceite)](#5-critérios-de-aceite)
6. [[Documentação de Apoio e Guia de Deploy](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#6-documenta%C3%A7%C3%A3o-de-apoio-e-guia-de-deploy)](#6-documentação-de-apoio-e-guia-de-deploy)
   - [[6.1 Pré-requisitos de Sistema](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#61-pr%C3%A9-requisitos-de-sistema)](#61-pré-requisitos-de-sistema)
   - [[6.2 Instalação e Configuração do Ambiente Local](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#62-instala%C3%A7%C3%A3o-e-configura%C3%A7%C3%A3o-do-ambiente-local)](#62-instalação-e-configuração-do-ambiente-local)
   - [[6.3 Configuração do Banco de Dados (Aiven / MySQL)](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#63-configura%C3%A7%C3%A3o-do-banco-de-dados-aiven--mysql)](#63-configuração-do-banco-de-dados-aiven--mysql)
   - [[6.4 Execução da Aplicação e Dashboard](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#64-execu%C3%A7%C3%A3o-da-aplica%C3%A7%C3%A3o-e-dashboard)](#64-execução-da-aplicação-e-dashboard)
   - [[6.5 Instruções de Deploy em Produção](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#65-instru%C3%A7%C3%B5es-de-deploy-em-produ%C3%A7%C3%A3o)](#65-instruções-de-deploy-em-produção)

---

## 1. Contexto

O projeto THAF nasce da constatação de que a empresa não possui um software dedicado à gestão de manutenção mecânica. Atualmente, os processos de abertura, execução e fechamento de ordens de serviço são realizados exclusivamente em meio físico (papel), o que gera gargalos de comunicação entre a gestão e os técnicos e compromete a rastreabilidade das intervenções. Esse cenário afeta diretamente os setores de manutenção e gestão da indústria.

**Stakeholders identificados:**

| Stakeholder | Papel | Dor / Necessidade |
|---|---|---|
| **Cléber** | Gerente do setor mecânico | Lida com planilhas manuais e sistemas desatualizados que causam perda de histórico dos equipamentos, impedindo a manutenção preditiva |
| **Isabela** | Diretora do setor mecânico | Teme a recorrência de falhas críticas e acidentes; necessita de interface visual com indicadores gráficos para embasar decisões |
| **Júlio** | Auxiliar de montagem | Sofre com atrasos decorrentes de manutenções mal executadas, consequência da falta de controle sistêmico sobre histórico e planejamento das OS |

---

## 2. Objetivos

### Curto prazo
Consolidar um protótipo funcional com banco de dados integrado, cobrindo:
- Cadastro de ativos
- Controle de ordens de serviço
- Gestão de usuários
- Controle de estoque de peças
- Validação da lógica de dados e navegação dos menus junto ao setor de manutenção e à gestão

### Médio e longo prazo
- **Gestão de ativos e custos:** inventário hierárquico por TAGs, matriz de criticidade, controle do ciclo de vida dos equipamentos (garantias e depreciação), gestão financeira e de contratos.
- **Controle operacional pleno:** cronogramas preventivos, escalas da equipe técnica e apontamento de horas.
- **Módulo de inteligência:** KPIs em tempo real (MTBF, MTTR, disponibilidade, backlog), monitoramento de downtime e análise de causa raiz.

---

## 3. Escopo

O sistema abrange:
- Gestão de ativos (máquinas e equipamentos)
- Controle de ordens de serviço para manutenções corretivas e preventivas
- Acompanhamento do status e da carga de trabalho dos técnicos
- Controle de estoque de peças de reposição
- Geração de cronogramas de manutenção preventiva
- Gerenciamento completo de usuários (cadastro, edição, listagem e exclusão)

### Fora do escopo
- Fornecimento, instalação ou manutenção de hardware físico (computadores, tablets ou servidores locais)
- Instalação de sensores físicos nas máquinas ou infraestrutura de rede/Wi-Fi própria
- Integração direta com CLPs do maquinário de fábrica (salvo especificação futura de uma API de IoT)
- Módulo completo de folha de pagamento ou contabilidade avançada (o sistema trata apenas de gestão de horas e custos diretos, sem substituir um ERP contábil ou sistema de RH completo)

### 3.1 Tecnologias Utilizadas

| Categoria | Ferramenta(s) |
|---|---|
| Linguagens | Python, SQL |
| Ambiente de desenvolvimento | Visual Studio Code (extensão MySQL) |
| Banco de dados | Aiven (sintaxe compatível MySQL/MariaDB) |
| Versionamento | Git + GitHub |
| Gestão de tarefas | Trello |
| Documentação | Notion, Google Docs, Excalidraw, Excel |
| Modelagem de dados | brModelo |
| Dashboard | Streamlit |
| IA generativa (apoio) | Gemini, ChatGPT, Claude |

### 3.2 Visão Geral da Solução

A solução proposta consiste na criação de um sistema com interface visual que permite aos usuários realizar registros de forma mais ágil do que o processo manual em papel, complementado por um menu de navegação no qual o operador escolhe o dado ou relatório que deseja consultar ou emitir. O diferencial está na interface simples, no banco de dados centralizado e na maior agilidade no controle das ordens de serviço.

**Fluxo de arquitetura:**

```
programa próprio → internet → banco de dados → dashboard
```

As operações realizadas na aplicação são persistidas remotamente e posteriormente consolidadas em uma camada de visualização.

### 3.3 Requisitos

#### Requisitos Funcionais — Essenciais

| ID | Descrição |
|---|---|
| **RF01** | Gestão de ativos: cadastro, visualização, edição e inativação de máquinas e equipamentos, mantendo histórico de manutenção e especificações técnicas |
| **RF02** | Controle de ordens de serviço: ciclo de vida completo de solicitações para manutenções corretivas ou preventivas |
| **RF04** | Controle de peças e estoque: gerenciamento de insumos, registros de movimentação e geração de alertas para estoque mínimo |
| **RF05** | Cronograma de manutenção preventiva: criação e gestão de calendários baseados em tempo ou uso |
| **RF06** | Cadastro de usuários |
| **RF08** | Listagem de usuários com filtros |
| **RF09** | Atualização de credenciais e permissões |

#### Requisitos Funcionais — Importantes

| ID | Descrição |
|---|---|
| **RF07** | Deleção de usuários |
| **RF03** | Rastreamento do status dos técnicos em tempo real (disponibilidade, carga de trabalho, estado de atendimento) |

#### Requisitos Não Funcionais

- Persistência em SGBD relacional compatível com sintaxe MySQL/MariaDB, utilizando `AUTO_INCREMENT`, `ENUM`, `BIGINT` e `TIMESTAMP`.
- Integridade referencial rígida via chaves estrangeiras com `ON DELETE RESTRICT` e `ON UPDATE CASCADE`.
- Validações nativas via `CHECK constraints` para prevenir estoques ou custos negativos.
- Criptografia/hashing de senhas antes da gravação na aplicação e no SGBD.
- Lógica de controle em **Python 3**, com portabilidade multiplataforma (Windows, Linux, macOS).
- Registro compulsório de timestamp e endereço IP em acessos e operações críticas.
- Desempenho: consultas simples com resposta < 2 segundos; SGBD suportando no mínimo 20 conexões simultâneas ativas.
- Mascaramento parcial de dados sensíveis para usuários sem privilégio administrativo.
- Feedback visual imediato em operações de escrita, evitando cliques duplos.

#### Regras de Negócio (RN-001 a RN-014)

| ID | Regra |
|---|---|
| **RN-001** | Mapeamento físico e departamental dos setores para alocação de ativos e equipes |
| **RN-002** | Gerenciamento de colaboradores parametrizado por cargos e perfis de carga, com status de disponibilidade em tempo real |
| **RN-003** | Registro automatizado de logs de auditoria (IP, timestamp, resultado das tentativas de autenticação) |
| **RN-004** | Catalogação de engenharia para registro centralizado de fichas técnicas e fabricantes |
| **RN-005** | Controle individual de ativos via TAGs exclusivas e números de série |
| **RN-006** | Monitoramento do estado operacional dos ativos e parametrização de planos de manutenção padrão |
| **RN-007** | Descrição detalhada da falha, data de abertura e atribuição de responsável técnico na OS |
| **RN-008** | Apontamento obrigatório dos horários exatos de início e término das intervenções mecânicas |
| **RN-009** | Controle quantitativo e financeiro do estoque, com trava contra saldo negativo |
| **RN-010** | Vinculação e baixa automatizada de materiais apenas mediante justificativa em OS |
| **RN-011** | Inventário do estado de conservação do ferramental |
| **RN-012** | Fluxo digital de cautela e movimentação de ferramentas atrelado à OS |
| **RN-013** | Mapeamento da matriz de riscos ambientais/operacionais e definição de EPIs obrigatórios (conformidade NR-01) |
| **RN-014** | Bloqueio sistêmico automatizado na execução da OS caso riscos e EPIs não estejam devidamente registrados |

---

## 4. Cronograma

O cronograma está estruturado em quatro etapas sequenciais que antecedem o marco final de homologação:

| Etapa | Duração |
|---|---|
| Planejamento | 10 dias |
| Montagem do circuito | 20 dias |
| Programação do sistema | 10 dias |
| Testes operacionais | 5 dias |

**Entrega definitiva do projeto:** 30 de julho de 2026.

### 4.1 Divisão de Tarefas

A divisão de tarefas e o gerenciamento das atividades do projeto são estruturados e acompanhados de forma centralizada via **Trello**, através do quadro oficial:

🔗 [[Quadro do Projeto no Trello](https://trello.com/b/zAcrbtWc/sa-ma78-thaf)](https://trello.com/b/zAcrbtWc/sa-ma78-thaf)

Esse controle operacional atua integrado ao gerenciamento de configuração e versionamento de código via Git/GitHub, além da consolidação da documentação técnica no Notion — assegurando rastreabilidade das entregas, distribuição transparente de responsabilidades e governança do desenvolvimento.

### 4.2 Riscos e Plano de Mitigação

| Domínio | Riscos identificados |
|---|---|
| **Segurança e governança de dados** | Vazamento de informações sensíveis; acesso não autorizado; vulnerabilidades por configurações de segurança fracas |
| **Infraestrutura e persistência de dados** | Perda integral do banco de dados (falha humana, hardware ou backup); conflitos de concorrência em edições simultâneas |
| **Operacional e fluxo de trabalho** | Atrasos no cronograma; divergência entre estoque físico e sistêmico (furo de estoque); execução de manutenções sem uso de EPIs obrigatórios |

### 4.3 Diagramação e Artefatos do Projeto

Artefatos visuais elaborados para subsidiar a análise de qualidade, a modelagem estática do sistema e a validação do fluxo de navegação.

#### 4.3.1 Diagrama de Ishikawa (Causa e Efeito)

Ferramenta visual de gestão da qualidade concebida por Kaoru Ishikawa, utilizada para mapear e categorizar sistematicamente as causas potenciais de um problema (efeito), permitindo análise investigativa direcionada à causa-raiz.

**Categorias mapeadas:** Métodos, Mão de Obra, Máquinas, Materiais, Medição, Meio Ambiente — todas convergindo para o problema central: *falta de um sistema de gestão de manutenção mecânica*.

#### 4.3.2 Diagrama de Objetos (UML)

Fornece uma representação estática (*snapshot*) do estado do sistema em um momento específico da execução, exibindo instâncias concretas das classes, valores de atributos e vínculos estruturais. Fundamental para validar a coerência de diagramas de classes complexos.

🔗 [[Diagrama de Objetos — Excalidraw](https://excalidraw.com/#room=10b45dbc7c861fda7f5a,OkXb1mWCkzV_1baXcQvNeQ)](https://excalidraw.com/#room=10b45dbc7c861fda7f5a,OkXb1mWCkzV_1baXcQvNeQ)

#### 4.3.3 Protótipo de Média Fidelidade

Representação digital intermediária da interface do produto, focada no alinhamento da arquitetura da informação, hierarquia visual e validação do fluxo de navegação. Emprega componentes estruturais reais, mas omite propositalmente detalhes estéticos finais (paletas de cores, tipografias, ilustrações complexas), mantendo o foco em usabilidade e funcionalidade.

🔗 [[Protótipo de Média Fidelidade — Excalidraw](https://excalidraw.com/#room=cb8e5eb717ff3141d141,WJoWlhy_u9gksVjyEbD2-g)](https://excalidraw.com/#room=cb8e5eb717ff3141d141,WJoWlhy_u9gksVjyEbD2-g)

#### 4.3.4 Diagrama de Classes (UML)

Representa a estrutura estática fundamental do sistema, mapeando a arquitetura do modelo de domínio e as regras de negócio: classes, atributos, métodos e relacionamentos estruturais (associações, agregações, composições, heranças) com suas multiplicidades. Base teórica para a implementação orientada a objetos e para a modelagem do banco de dados.

🔗 [[Diagrama de Classes — Excalidraw](https://excalidraw.com/#room=10b45dbc7c861fda7f5a,OkXb1mWCkzV_1baXcQvNeQ)](https://excalidraw.com/#room=10b45dbc7c861fda7f5a,OkXb1mWCkzV_1baXcQvNeQ)

#### 4.3.5 Diagrama de Casos de Uso (UML)

Visão comportamental de alto nível da aplicação, explicitando limites do sistema e interações entre atores (usuários finais, administradores, sistemas externos) e os serviços oferecidos. Inclui relacionamentos `<<include>>`, `<<extend>>` e generalização.

🔗 [[Diagrama de Casos de Uso — Excalidraw](https://excalidraw.com/#room=6404293f1d1b0010bfbc,tn7N8GG5m_aHtdHlhNI60Q)](https://excalidraw.com/#room=6404293f1d1b0010bfbc,tn7N8GG5m_aHtdHlhNI60Q)

#### 4.3.6 Diagrama de Atividades (UML)

Modela o fluxo de trabalho (*workflow*) e a lógica sequencial de processos/algoritmos: encadeamento de etapas, pontos de decisão condicional, execução paralela de tarefas e transições de estado. Uso de raias de responsabilidade (*swimlanes*) para segmentar o fluxo entre atores/componentes.

🔗 [[Diagrama de Atividades — Excalidraw](https://excalidraw.com/#room=SEU_LINK_AQUI)](https://excalidraw.com/#room=SEU_LINK_AQUI)

> ⚠️ **Nota:** o link acima parece ser um placeholder (`SEU_LINK_AQUI`) no documento original — atualizar com a URL real do Excalidraw.

#### 4.3.7 Estrutura Analítica do Projeto (EAP)

Fundamentada no Guia PMBOK, a EAP (*Work Breakdown Structure* — WBS) consiste na decomposição hierárquica e orientada às entregas do escopo total do projeto, do nível macro até os pacotes de trabalho (*work packages*). Estabelece a linha de base do escopo (*scope baseline*) e evita o desvio de escopo (*scope creep*).

🔗 [[EAP — Excalidraw](https://excalidraw.com/#room=e1807907b3eb6a95f42c,EO2tAbCB8kyBMh_n50OSug)](https://excalidraw.com/#room=e1807907b3eb6a95f42c,EO2tAbCB8kyBMh_n50OSug)

#### 4.3.8 Diagrama de Sequência (UML)

Descreve a troca de mensagens entre objetos e componentes do sistema ao longo de uma linha do tempo cronológica, mapeando linhas de vida (*lifelines*), focos de controle e tipos de mensagens (síncronas, assíncronas, de retorno). Fundamental para detalhar a arquitetura interna e validar a comunicação entre camadas (interface, regras de negócio, persistência).

🔗 [[Diagrama de Sequência — Excalidraw](https://excalidraw.com/#room=c975ecc84a88ec8d0d88,_JlefqJMuvRkDK0SGL9wsQ)](https://excalidraw.com/#room=c975ecc84a88ec8d0d88,_JlefqJMuvRkDK0SGL9wsQ)

---

## 5. Critérios de Aceite

**Hipótese central a ser validada:** o sistema torna o processo de manutenção mais rápido e organizado em comparação ao controle em papel.

A validação ocorrerá por meio de testes conduzidos pelo setor de manutenção em conjunto com a gestão, com expectativa de feedback positivo quanto à lógica de dados desenvolvida e à proposta de navegação dos menus, assegurando que os requisitos da fase de protótipo tenham sido plenamente atendidos.

**Bateria de testes prevista:**
- Testes funcionais fim a fim
- Integração entre banco de dados e nuvem
- Resiliência e tolerância a falhas
- Validação e precisão de dashboards
- Desempenho e carga
- Segurança e controle de acesso
- Compatibilidade e responsividade de interface
- Concorrência de dados
- Backup e recuperação de desastres
- Usabilidade e acessibilidade

---

## 6. Documentação de Apoio e Guia de Deploy

Diretrizes técnicas e procedimentos operacionais para configuração do ambiente de desenvolvimento, instalação de dependências, integração com o banco de dados remoto e execução da aplicação THAF em ambientes de desenvolvimento e produção.

### 6.1 Pré-requisitos de Sistema

1. **Python 3.10 ou superior** — ambiente de execução principal.
2. **Git** — controle de versão para clonagem do repositório.
3. **Acesso à Internet / Conexão SGBD** — permissão de tráfego de saída na porta correspondente para comunicação com a instância MySQL hospedada na nuvem (Aiven).
4. **Navegador Web** — Google Chrome, Mozilla Firefox ou Microsoft Edge atualizados, para renderização da interface Streamlit.

### 6.2 Instalação e Configuração do Ambiente Local

**Passo 1 — Clonar o repositório Git**

Faça o download do código-fonte armazenado no repositório oficial do projeto no GitHub.

**Passo 2 — Configurar o ambiente virtual (venv)**

Recomenda-se a isolação das bibliotecas e pacotes do Python por meio de um ambiente virtual:

*No Windows (DOS):*
```bat
python -m venv venv
.\venv\Scripts\activate
```

*No Linux / macOS (Bash):*
```bash
python3 -m venv venv
source venv/bin/activate
```

**Passo 3 — Instalação das dependências**

Instale todos os módulos do Python descritos no arquivo de especificação do projeto (`requirements.txt`):

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 6.3 Configuração do Banco de Dados (Aiven / MySQL)

**Arquivo de variáveis de ambiente (`.env`)**

Crie um arquivo `.env` na raiz do projeto (utilizando o modelo `.env.example`) para armazenar as credenciais de conexão do SGBD remoto da Aiven, sem expor senhas no código-fonte:

```env
DB_HOST=mysql-thaf-instancia.aivencloud.com
DB_PORT=25732
DB_USER=seu_usuario
DB_PASSWORD=sua_senha_segura
DB_NAME=thaf_db
```

**Inicialização do schema SQL**

Caso o banco na nuvem ainda não possua a estrutura criada, execute o script de DDL (`schema.sql`) localizado na pasta `database/` para geração automatizada das tabelas, chaves estrangeiras, restrições `CHECK` e índices.

### 6.4 Execução da Aplicação e Dashboard

Para inicializar a interface visual do sistema desenvolvida em Streamlit, execute no terminal:

```bash
streamlit run app.py
```

### 6.5 Instruções de Deploy em Produção

- **Hospedagem da Interface:** a aplicação desenvolvida em Streamlit pode ser publicada em serviços PaaS como Streamlit Community Cloud, Render ou AWS, associando o repositório do GitHub para compilação automatizada a cada novo *commit*.
- **Gestão de Segredos (*Secrets*):** em ambiente produtivo, as variáveis do arquivo `.env` (credenciais da Aiven) devem ser cadastradas diretamente nos *Secrets* da plataforma de hospedagem, garantindo a criptografia e a conformidade com as regras de segurança e privacidade dos dados.