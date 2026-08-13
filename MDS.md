<html>
<body>
<!--StartFragment--><html><head></head><body><h1>MDS — Desenvolvimento do Sistema — THAF</h1>
<h2>Sumário</h2>
<ol>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#1%EF%B8%8F%E2%83%A3-levantamento-de-requisitos">Levantamento de Requisitos</a>
<ul>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#requisitos-funcionais">Requisitos Funcionais</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#requisitos-n%C3%A3o-funcionais">Requisitos Não Funcionais</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#2%EF%B8%8F%E2%83%A3-modelagem-do-sistema">Modelagem do Sistema</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#3%EF%B8%8F%E2%83%A3-desenvolvimento">Desenvolvimento</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#4%EF%B8%8F%E2%83%A3-testes-do-sistema">Testes do Sistema</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#5%EF%B8%8F%E2%83%A3-gerenciamento-de-configura%C3%A7%C3%A3o">Gerenciamento de Configuração</a></li>
</ol>
<hr>
<h2>1️⃣ Levantamento de Requisitos</h2>
<h3>Requisitos Funcionais</h3>
<blockquote>
<p>📌 Este documento apresenta os requisitos funcionais <strong>RF01 a RF09</strong>, referentes ao núcleo de gestão de ativos, ordens de serviço e usuários. Para a lista completa (RF01 a RF13, incluindo compras, avarias, turmas e validação técnica), consulte a página <a href="https://claude.ai/chat/Requisitos-Funcionais-THAF.md">Requisitos Funcionais — THAF</a>.</p>
</blockquote>

ID | Nome | Descrição resumida | Prioridade | Atores | Requisitos Associados
-- | -- | -- | -- | -- | --
RF01 | Gestão de Ativos (Máquinas/Equipamentos) | Cadastro, edição, visualização e inativação de ativos, mantendo histórico de manutenção e características técnicas | Essencial | Gerente, Coordenador | RF02, RF05, RN-004, RN-005, RN-006
RF02 | Controle de Ordens de Serviço (OS) | Abertura, acompanhamento, atualização e encerramento de OS para manutenções corretivas ou preventivas | Essencial | Supervisor, Técnico | RF01, RF03, RF04, RN-007, RN-008, RN-010, RN-012, RN-014
RF03 | Status de Técnicos e Mão de Obra | Rastreamento e exibição da disponibilidade, carga de trabalho e status atual dos técnicos | Importante | Coordenador, Supervisor | RF02, RN-007, RN-008
RF04 | Controle de Peças e Estoque | Gerenciamento do estoque de peças, registrando entradas, saídas e alertas de estoque mínimo | Essencial | Gerente, Técnico | RF02, RN-009, RN-010, RN-011, RN-012
RF05 | Cronograma de Manutenção Preventiva | Geração e gestão de calendário automático ou manual para manutenções preventivas baseadas em tempo ou uso | Essencial | Coordenador, Gerente | RF01, RF02, RN-006
RF06 | Cadastrar Usuário | Criação de novos usuários, atribuindo credenciais e perfis de acesso | Essencial | Gerente | RF08, RF09, RN-002, RN-003
RF07 | Deletar Usuário | Remoção de um usuário | Importante | Gerente | RF06, RF08, RN-003
RF08 | Listar Usuários | Exibição de lista de usuários cadastrados, com filtragem por status e perfil | Essencial | Gerente | RF06, RF07, RF09, RN-002
RF09 | Atualizar Usuário | Alteração das informações cadastrais, senha ou permissões de um usuário existente | Essencial | Gerente | RF06, RF08, RN-002, RN-003


<hr>
<h2>4️⃣ Testes do Sistema</h2>
<ul>
<li>Testes de Funcionalidade End-to-End (Fim a Fim)</li>
<li>Testes de Integração e Sincronização (Banco de Dados e Nuvem)</li>
<li>Testes de Resiliência e Tolerância a Falhas</li>
<li>Testes de Validação e Precisão de Dashboards</li>
<li>Testes de Desempenho (Performance) e Carga</li>
<li>Testes de Segurança e Controle de Acesso</li>
<li>Testes de Compatibilidade e Responsividade (Interface)</li>
<li>Testes de Concorrência (Concorrência de Dados)</li>
<li>Testes de Backup e Recuperação de Desastres (Disaster Recovery)</li>
<li>Testes de Usabilidade e Acessibilidade</li>
</ul>
<hr>
<h2>5️⃣ Gerenciamento de Configuração</h2>
<p><strong>Como o código será controlado e versionado:</strong></p>
<p>A equipe controlará as versões do código utilizando <strong>Git</strong>, armazenando o projeto no <strong>GitHub</strong>, onde será possível salvar todas as alterações feitas ao longo do desenvolvimento. Após os testes, as modificações serão integradas à versão principal, garantindo organização, segurança e controle das mudanças realizadas no projeto.</p>
<p>Links de outros recursos utilizados também são armazenados no GitHub. Após tudo estar no lugar, a documentação do trabalho será organizada no <strong>Notion</strong>.</p></body></html><!--EndFragment-->
</body>
</html># MDS — Desenvolvimento do Sistema — THAF

## Sumário

1. [[Levantamento de Requisitos](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#1%EF%B8%8F%E2%83%A3-levantamento-de-requisitos)](#1️⃣-levantamento-de-requisitos)
   - [[Requisitos Funcionais](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#requisitos-funcionais)](#requisitos-funcionais)
   - [[Requisitos Não Funcionais](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#requisitos-n%C3%A3o-funcionais)](#requisitos-não-funcionais)
2. [[Modelagem do Sistema](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#2%EF%B8%8F%E2%83%A3-modelagem-do-sistema)](#2️⃣-modelagem-do-sistema)
3. [[Desenvolvimento](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#3%EF%B8%8F%E2%83%A3-desenvolvimento)](#3️⃣-desenvolvimento)
4. [[Testes do Sistema](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#4%EF%B8%8F%E2%83%A3-testes-do-sistema)](#4️⃣-testes-do-sistema)
5. [[Gerenciamento de Configuração](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#5%EF%B8%8F%E2%83%A3-gerenciamento-de-configura%C3%A7%C3%A3o)](#5️⃣-gerenciamento-de-configuração)

---

## 1️⃣ Levantamento de Requisitos

### Requisitos Funcionais

> 📌 Este documento apresenta os requisitos funcionais **RF01 a RF09**, referentes ao núcleo de gestão de ativos, ordens de serviço e usuários. Para a lista completa (RF01 a RF13, incluindo compras, avarias, turmas e validação técnica), consulte a página [[Requisitos Funcionais — THAF](https://claude.ai/chat/Requisitos-Funcionais-THAF.md)](Requisitos-Funcionais-THAF.md).

| ID | Nome | Descrição resumida | Prioridade | Atores | Requisitos Associados |
|---|---|---|---|---|---|
| **RF01** | Gestão de Ativos (Máquinas/Equipamentos) | Cadastro, edição, visualização e inativação de ativos, mantendo histórico de manutenção e características técnicas | Essencial | Gerente, Coordenador | RF02, RF05, RN-004, RN-005, RN-006 |
| **RF02** | Controle de Ordens de Serviço (OS) | Abertura, acompanhamento, atualização e encerramento de OS para manutenções corretivas ou preventivas | Essencial | Supervisor, Técnico | RF01, RF03, RF04, RN-007, RN-008, RN-010, RN-012, RN-014 |
| **RF03** | Status de Técnicos e Mão de Obra | Rastreamento e exibição da disponibilidade, carga de trabalho e status atual dos técnicos | Importante | Coordenador, Supervisor | RF02, RN-007, RN-008 |
| **RF04** | Controle de Peças e Estoque | Gerenciamento do estoque de peças, registrando entradas, saídas e alertas de estoque mínimo | Essencial | Gerente, Técnico | RF02, RN-009, RN-010, RN-011, RN-012 |
| **RF05** | Cronograma de Manutenção Preventiva | Geração e gestão de calendário automático ou manual para manutenções preventivas baseadas em tempo ou uso | Essencial | Coordenador, Gerente | RF01, RF02, RN-006 |
| **RF06** | Cadastrar Usuário | Criação de novos usuários, atribuindo credenciais e perfis de acesso | Essencial | Gerente | RF08, RF09, RN-002, RN-003 |
| **RF07** | Deletar Usuário | Remoção de um usuário | Importante | Gerente | RF06, RF08, RN-003 |
| **RF08** | Listar Usuários | Exibição de lista de usuários cadastrados, com filtragem por status e perfil | Essencial | Gerente | RF06, RF07, RF09, RN-002 |
| **RF09** | Atualizar Usuário | Alteração das informações cadastrais, senha ou permissões de um usuário existente | Essencial | Gerente | RF06, RF08, RN-002, RN-003 |

### Requisitos Não Funcionais

| ID | Nome | Descrição |
|---|---|---|
| **RNF01** | Tecnologia de Banco de Dados | Persistência em SGBD Relacional compatível com sintaxe MySQL/MariaDB (`AUTO_INCREMENT`, `ENUM`, `BIGINT`, `TIMESTAMP`) |
| **RNF02** | Integridade e Consistência de Dados | Integridade referencial rígida (`FOREIGN KEY` com `ON DELETE RESTRICT` e `ON UPDATE CASCADE`) e `CHECK constraints` contra estoque/custos negativos |
| **RNF03** | Segurança e Criptografia | Criptografia/hashing de senhas na aplicação antes da gravação no banco de dados (campo `senha VARCHAR(255)`) |
| **RNF04** | Portabilidade e Linguagem | Lógica de controle em Python 3, garantindo portabilidade multiplataforma (Windows, Linux, macOS) |
| **RNF05** | Rastreabilidade (Auditoria) | Registro obrigatório de metadados de segurança: timestamp e IP de origem em toda tentativa de acesso e operação crítica |
| **RNF06** | Tempo de Resposta | Processamento de consultas simples em menos de 2 segundos sob condições normais de uso |
| **RNF07** | Concorrência de Dados | SGBD suportando no mínimo 20 conexões simultâneas ativas sem degradação perceptível de desempenho |
| **RNF08** | Mascaramento de Dados | Ocultação parcial de dados sensíveis (ex: partes do CPF ou tokens) para usuários sem privilégios de administrador |
| **RNF09** | Feedback de Operação | Confirmações visuais imediatas para operações de escrita, evitando cliques duplos do usuário |

---

## 2️⃣ Modelagem do Sistema

**Fluxo do sistema:**

```
PROGRAMA PRÓPRIO → INTERNET → BANCO DE DADOS → DASHBOARD
```

---

## 3️⃣ Desenvolvimento

**Tecnologias utilizadas no projeto:**

| Categoria | Ferramenta(s) |
|---|---|
| Linguagens de programação | Python, SQL |
| Ambiente de desenvolvimento | Visual Studio Code (extensão MySQL) |
| Banco de dados | Aiven |
| Gestão de tarefas | Trello |
| Versionamento | GitHub, Git |
| Documentação | Google Docs, Notion, Excalidraw |
| Dashboard | Streamlit |
| IA generativa (apoio) | Gemini, ChatGPT, Claude |
| Planilhas de apoio | Excel |
| Modelagem de dados | brModelo |

---

## 4️⃣ Testes do Sistema

- Testes de Funcionalidade End-to-End (Fim a Fim)
- Testes de Integração e Sincronização (Banco de Dados e Nuvem)
- Testes de Resiliência e Tolerância a Falhas
- Testes de Validação e Precisão de Dashboards
- Testes de Desempenho (Performance) e Carga
- Testes de Segurança e Controle de Acesso
- Testes de Compatibilidade e Responsividade (Interface)
- Testes de Concorrência (Concorrência de Dados)
- Testes de Backup e Recuperação de Desastres (Disaster Recovery)
- Testes de Usabilidade e Acessibilidade

---

## 5️⃣ Gerenciamento de Configuração

**Como o código será controlado e versionado:**

A equipe controlará as versões do código utilizando **Git**, armazenando o projeto no **GitHub**, onde será possível salvar todas as alterações feitas ao longo do desenvolvimento. Após os testes, as modificações serão integradas à versão principal, garantindo organização, segurança e controle das mudanças realizadas no projeto.

Links de outros recursos utilizados também são armazenados no GitHub. Após tudo estar no lugar, a documentação do trabalho será organizada no **Notion**.