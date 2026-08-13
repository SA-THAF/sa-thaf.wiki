<html>
<body>
<!--StartFragment--><html><head></head><body><h1>MGP — Gestão do Projeto — THAF</h1>
<h2>Sumário</h2>
<ol>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#1%EF%B8%8F%E2%83%A3-nome-do-projeto">Nome do Projeto</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#2%EF%B8%8F%E2%83%A3-objetivo-do-projeto">Objetivo do Projeto</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#3%EF%B8%8F%E2%83%A3-regras-de-neg%C3%B3cio">Regras de Negócio</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#requisitos-n%C3%A3o-funcionais">Requisitos Não Funcionais</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#exclus%C3%B5es-de-escopo">Exclusões de Escopo</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#4%EF%B8%8F%E2%83%A3-stakeholders">Stakeholders</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#5%EF%B8%8F%E2%83%A3-cronograma-do-projeto">Cronograma do Projeto</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#6%EF%B8%8F%E2%83%A3-riscos-do-projeto">Riscos do Projeto</a></li>
</ol>
<hr>
<h2>1️⃣ Nome do Projeto</h2>
<p><strong>Equipe THAF</strong> - Sistema de Manutenção Mecânica Empresarial.</p>
<hr>
<h2>2️⃣ Objetivo do Projeto</h2>
<p><strong>Para que esse sistema será utilizado?</strong></p>
<ul>
<li><strong>Gestão de Ativos e Custos:</strong> inventário hierárquico (TAGs), matriz de criticidade, controle completo do ciclo de vida (garantias e depreciação) e gestão financeira e de contratos.</li>
<li><strong>Controle Operacional:</strong> gerenciamento de ordens de serviço, cronogramas preventivos, controle de estoque de peças, escalas da equipe técnica e apontamento de horas.</li>
<li><strong>Inteligência e KPIs:</strong> monitoramento de downtime, análise de causa raiz e indicadores globais de performance em tempo real (MTBF, MTTR, Disponibilidade e Backlog).</li>
</ul>
<hr>
<h2>3️⃣ Regras de Negócio</h2>
<blockquote>
<p>📌 Este documento apresenta as regras de negócio <strong>RN-001 a RN-014</strong>, que compõem o núcleo essencial do sistema. Para a lista completa (RN-001 a RN-021), consulte a página <a href="https://claude.ai/chat/Regras-de-Negocio-THAF.md">Regras de Negócio — THAF</a>.</p>
</blockquote>

ID | Nome | Descrição resumida | Prioridade | Atores | Requisitos Associados
-- | -- | -- | -- | -- | --
RN-001 | Cadastro e Mapeamento de Setores | Mapeamento físico e departamental da indústria, garantindo organização estrutural para alocação de ativos e equipes | Essencial | Gerente, Coordenador | RF01
RN-002 | Controle de Usuários e Perfis de Carga | Gerenciamento de colaboradores parametrizado por cargos e níveis de experiência, com status de disponibilidade em tempo real | Essencial | Gerente, Coordenador | RF03, RF06, RF08, RF09
RN-003 | Auditoria e Segurança de Acessos (Logs) | Registro automatizado de acessos, IPs, timestamps e sucesso/falha de autenticação | Importante | Supervisor, Diretor, Gerente | RF06, RF07, RF08, RF09
RN-004 | Catalogação de Engenharia e Modelos | Repositório centralizado para fichas técnicas, fabricantes e especificações de potência dos modelos de máquinas | Essencial | Coordenador, Supervisor | RF01
RN-005 | Inventário de Chão de Fábrica e Rastreabilidade | Rastreabilidade individual de equipamentos via TAGs exclusivas e números de série | Essencial | Coordenador, Técnico | RF01
RN-006 | Monitoramento de Status Operacional | Controle e visualização do estado operacional de cada ativo, com parametrização do tipo de manutenção padrão | Essencial | Técnico, Supervisor | RF01, RF05
RN-007 | Gestão de Ordens de Serviço (OS) | Gerenciamento do ciclo de vida dos chamados: descrição da falha, data de abertura, status e técnico executor | Essencial | Técnico, Supervisor | RF02, RF03
RN-008 | Apontamento de Horas Lançadas | Registro obrigatório do horário exato de início e término de cada intervenção mecânica | Essencial | Técnico | RF02, RF03
RN-009 | Controle de Estoque de Peças de Reposição | Controle quantitativo e financeiro das peças/insumos, com travas contra saldo negativo | Essencial | Técnico, Supervisor | RF04
RN-010 | Apropriação de Materiais na OS | Vinculação direta e baixa automatizada de materiais no estoque, mediante justificativa em OS | Essencial | Técnico | RF02, RF04
RN-011 | Inventário e Conservação de Ferramental | Cadastro detalhado e monitoramento do estado de conservação e disponibilidade das ferramentas | Importante | Técnico | RF04
RN-012 | Movimentação e Cautela de Ferramentas | Fluxo digital de empréstimo atrelado à OS: retirada, previsão de entrega, devolução, solicitante, almoxarife e avarias | Essencial | Técnico | RF02, RF04
RN-013 | Mapeamento da Matriz de Riscos (NR-01) | Mapeamento dos riscos ambientais e operacionais por atividade, definindo EPIs obrigatórios | Essencial | Supervisor | RF02
RN-014 | Vinculação de Segurança e EPIs na OS | Bloqueio da execução da manutenção caso riscos e EPIs não estejam devidamente associados/validados | Essencial | Técnico, Supervisor | RF02


<hr>
<h2>6️⃣ Riscos do Projeto</h2>
<ul>
<li>Vazamento de dados (informações sensíveis)</li>
<li>Perda do banco de dados:
<ul>
<li>Falha humana</li>
<li>Falha de hardware</li>
<li>Erro de backup</li>
</ul>
</li>
<li>Acesso de usuário não autorizado</li>
<li>Segurança fraca ou mal configurada</li>
<li>Atraso no desenvolvimento do sistema</li>
<li>Diferença entre o estoque do sistema e o estoque real (furo de estoque)</li>
<li>Técnico realizar a manutenção sem os EPIs obrigatórios (burlar a segurança)</li>
<li>Dois usuários tentando alterar o mesmo dado ao mesmo tempo (conflito no sistema)</li>
</ul></body></html><!--EndFragment-->
</body>
</html># MGP — Gestão do Projeto — THAF

## Sumário

1. [[Nome do Projeto](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#1%EF%B8%8F%E2%83%A3-nome-do-projeto)](#1️⃣-nome-do-projeto)
2. [[Objetivo do Projeto](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#2%EF%B8%8F%E2%83%A3-objetivo-do-projeto)](#2️⃣-objetivo-do-projeto)
3. [[Regras de Negócio](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#3%EF%B8%8F%E2%83%A3-regras-de-neg%C3%B3cio)](#3️⃣-regras-de-negócio)
4. [[Requisitos Não Funcionais](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#requisitos-n%C3%A3o-funcionais)](#requisitos-não-funcionais)
5. [[Exclusões de Escopo](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#exclus%C3%B5es-de-escopo)](#exclusões-de-escopo)
6. [[Stakeholders](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#4%EF%B8%8F%E2%83%A3-stakeholders)](#4️⃣-stakeholders)
7. [[Cronograma do Projeto](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#5%EF%B8%8F%E2%83%A3-cronograma-do-projeto)](#5️⃣-cronograma-do-projeto)
8. [[Riscos do Projeto](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#6%EF%B8%8F%E2%83%A3-riscos-do-projeto)](#6️⃣-riscos-do-projeto)

---

## 1️⃣ Nome do Projeto

**Equipe THAF** - Sistema de Manutenção Mecânica Empresarial.

---

## 2️⃣ Objetivo do Projeto

**Para que esse sistema será utilizado?**

- **Gestão de Ativos e Custos:** inventário hierárquico (TAGs), matriz de criticidade, controle completo do ciclo de vida (garantias e depreciação) e gestão financeira e de contratos.
- **Controle Operacional:** gerenciamento de ordens de serviço, cronogramas preventivos, controle de estoque de peças, escalas da equipe técnica e apontamento de horas.
- **Inteligência e KPIs:** monitoramento de downtime, análise de causa raiz e indicadores globais de performance em tempo real (MTBF, MTTR, Disponibilidade e Backlog).

---

## 3️⃣ Regras de Negócio

> 📌 Este documento apresenta as regras de negócio **RN-001 a RN-014**, que compõem o núcleo essencial do sistema. Para a lista completa (RN-001 a RN-021), consulte a página [[Regras de Negócio — THAF](https://claude.ai/chat/Regras-de-Negocio-THAF.md)](Regras-de-Negocio-THAF.md).

| ID | Nome | Descrição resumida | Prioridade | Atores | Requisitos Associados |
|---|---|---|---|---|---|
| **RN-001** | Cadastro e Mapeamento de Setores | Mapeamento físico e departamental da indústria, garantindo organização estrutural para alocação de ativos e equipes | Essencial | Gerente, Coordenador | RF01 |
| **RN-002** | Controle de Usuários e Perfis de Carga | Gerenciamento de colaboradores parametrizado por cargos e níveis de experiência, com status de disponibilidade em tempo real | Essencial | Gerente, Coordenador | RF03, RF06, RF08, RF09 |
| **RN-003** | Auditoria e Segurança de Acessos (Logs) | Registro automatizado de acessos, IPs, timestamps e sucesso/falha de autenticação | Importante | Supervisor, Diretor, Gerente | RF06, RF07, RF08, RF09 |
| **RN-004** | Catalogação de Engenharia e Modelos | Repositório centralizado para fichas técnicas, fabricantes e especificações de potência dos modelos de máquinas | Essencial | Coordenador, Supervisor | RF01 |
| **RN-005** | Inventário de Chão de Fábrica e Rastreabilidade | Rastreabilidade individual de equipamentos via TAGs exclusivas e números de série | Essencial | Coordenador, Técnico | RF01 |
| **RN-006** | Monitoramento de Status Operacional | Controle e visualização do estado operacional de cada ativo, com parametrização do tipo de manutenção padrão | Essencial | Técnico, Supervisor | RF01, RF05 |
| **RN-007** | Gestão de Ordens de Serviço (OS) | Gerenciamento do ciclo de vida dos chamados: descrição da falha, data de abertura, status e técnico executor | Essencial | Técnico, Supervisor | RF02, RF03 |
| **RN-008** | Apontamento de Horas Lançadas | Registro obrigatório do horário exato de início e término de cada intervenção mecânica | Essencial | Técnico | RF02, RF03 |
| **RN-009** | Controle de Estoque de Peças de Reposição | Controle quantitativo e financeiro das peças/insumos, com travas contra saldo negativo | Essencial | Técnico, Supervisor | RF04 |
| **RN-010** | Apropriação de Materiais na OS | Vinculação direta e baixa automatizada de materiais no estoque, mediante justificativa em OS | Essencial | Técnico | RF02, RF04 |
| **RN-011** | Inventário e Conservação de Ferramental | Cadastro detalhado e monitoramento do estado de conservação e disponibilidade das ferramentas | Importante | Técnico | RF04 |
| **RN-012** | Movimentação e Cautela de Ferramentas | Fluxo digital de empréstimo atrelado à OS: retirada, previsão de entrega, devolução, solicitante, almoxarife e avarias | Essencial | Técnico | RF02, RF04 |
| **RN-013** | Mapeamento da Matriz de Riscos (NR-01) | Mapeamento dos riscos ambientais e operacionais por atividade, definindo EPIs obrigatórios | Essencial | Supervisor | RF02 |
| **RN-014** | Vinculação de Segurança e EPIs na OS | Bloqueio da execução da manutenção caso riscos e EPIs não estejam devidamente associados/validados | Essencial | Técnico, Supervisor | RF02 |

---

## Requisitos Não Funcionais

> 📌 Este documento apresenta os requisitos não funcionais **RNF01 a RNF05**. Para a lista completa (RNF01 a RNF09), consulte a página [[Requisitos Não-Funcionais — THAF](https://claude.ai/chat/Requisitos-Nao-Funcionais-THAF.md)](Requisitos-Nao-Funcionais-THAF.md).

| ID | Nome | Descrição |
|---|---|---|
| **RNF01** | Tecnologia de Banco de Dados | Persistência em SGBD Relacional compatível com sintaxe MySQL/MariaDB (`AUTO_INCREMENT`, `ENUM`, `BIGINT`, `TIMESTAMP`) |
| **RNF02** | Integridade e Consistência de Dados | Integridade referencial rígida (`FOREIGN KEY` com `ON DELETE RESTRICT` e `ON UPDATE CASCADE`) e `CHECK constraints` contra estoque/custos negativos |
| **RNF03** | Segurança e Criptografia | Criptografia/hashing de senhas na aplicação antes da gravação no banco (`senha VARCHAR(255)`) |
| **RNF04** | Portabilidade e Linguagem | Lógica de controle em Python 3, com portabilidade multiplataforma (Windows, Linux, macOS) |
| **RNF05** | Rastreabilidade (Auditoria) | Registro obrigatório de timestamp e IP de origem em acessos e operações críticas |

---

## Exclusões de Escopo

- Fornecimento, instalação ou manutenção de hardware físico (computadores, tablets ou servidores locais);
- Instalação de sensores físicos nas máquinas ou infraestrutura de rede/Wi-Fi própria;
- Integração direta com CLPs (Controladores Lógicos Programáveis) do maquinário de fábrica, a menos que seja especificada uma API de IoT posteriormente;
- Módulo completo de folha de pagamento ou contabilidade avançada — o sistema faz apenas a gestão de horas e custos diretos, sem substituir um ERP contábil ou sistema de RH completo.

---

## 4️⃣ Stakeholders

| Stakeholder | Perfil | Contexto |
|---|---|---|
| **Cléber** | 40 anos, gerente do setor mecânico | Lida com planilhas manuais e sistemas desatualizados que causam perda de histórico dos equipamentos. Essa limitação tecnológica impede a aplicação da manutenção preditiva e reduz a eficiência. Precisa modernizar a gestão para garantir a máxima disponibilidade do maquinário |
| **Isabela** | 45 anos, diretora do setor mecânico | Teve problemas recentes no setor e teme que novas falhas críticas e acidentes ocorram. Para evitar decisões baseadas em achismos, precisa de um sistema completo, com interface visual e gráficos para embasar suas decisões |
| **Júlio** | 31 anos, auxiliar de montagem | Reclama que não consegue trabalhar direito devido a "manutenções mal feitas", já que quebras constantes atrasam sua rotina. Culpa a equipe técnica pelos defeitos recorrentes, mas desconhece a raiz da situação — o problema real é a falta de controle do sistema de gestão, que falha no histórico e no planejamento adequado das ordens de serviço |

---

## 5️⃣ Cronograma do Projeto

| Etapa | Tempo estimado |
|---|---|
| Planejamento | 10 dias |
| Montagem do circuito | 20 dias |
| Programação | 10 dias |
| Testes | 5 dias |
| **Entrega** | **30 de julho de 2026** |

---

## 6️⃣ Riscos do Projeto

- Vazamento de dados (informações sensíveis)
- Perda do banco de dados:
  - Falha humana
  - Falha de hardware
  - Erro de backup
- Acesso de usuário não autorizado
- Segurança fraca ou mal configurada
- Atraso no desenvolvimento do sistema
- Diferença entre o estoque do sistema e o estoque real (furo de estoque)
- Técnico realizar a manutenção sem os EPIs obrigatórios (burlar a segurança)
- Dois usuários tentando alterar o mesmo dado ao mesmo tempo (conflito no sistema)