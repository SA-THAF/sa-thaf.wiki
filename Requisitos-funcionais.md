<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Requisitos Funcionais — Projeto THAF</h1>
<h2>Sumário</h2>
<ul>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf01--gest%C3%A3o-de-ativos-m%C3%A1quinasequipamentos">RF01 — Gestão de Ativos (Máquinas/Equipamentos)</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf02--controle-de-ordens-de-servi%C3%A7o-os">RF02 — Controle de Ordens de Serviço (OS)</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf03--status-de-t%C3%A9cnicos-e-m%C3%A3o-de-obra">RF03 — Status de Técnicos e Mão de Obra</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf04--controle-de-pe%C3%A7as-e-estoque">RF04 — Controle de Peças e Estoque</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf05--cronograma-de-manuten%C3%A7%C3%A3o-preventiva">RF05 — Cronograma de Manutenção Preventiva</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf06--cadastrar-usu%C3%A1rio">RF06 — Cadastrar Usuário</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf07--deletar-usu%C3%A1rio">RF07 — Deletar Usuário</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf08--listar-usu%C3%A1rios">RF08 — Listar Usuários</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf09--atualizar-usu%C3%A1rio">RF09 — Atualizar Usuário</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf10--solicita%C3%A7%C3%A3o-de-compras-de-materiais">RF10 — Solicitação de Compras de Materiais</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf11--registro-de-avaria-e-quebra-de-ferramentas">RF11 — Registro de Avaria e Quebra de Ferramentas</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf12--gest%C3%A3o-de-turmas-e-aloca%C3%A7%C3%A3o-acad%C3%AAmica">RF12 — Gestão de Turmas e Alocação Acadêmica</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf13--valida%C3%A7%C3%A3o-t%C3%A9cnica-e-encerramento-de-os">RF13 — Validação Técnica e Encerramento de O.S.</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#tabela-resumo">Tabela Resumo</a></li>
</ul>
<hr>
<h2>RF01 — Gestão de Ativos (Máquinas/Equipamentos)</h2>

Campo | Detalhe
-- | --
Descrição | O sistema deve permitir o cadastro, edição, visualização e inativação de ativos (máquinas e equipamentos), mantendo o histórico de manutenção e características técnicas
Prioridade | ✅ Essencial
Atores | Gerente, Coordenador
Requisitos Associados | RF02, RF05, RN-004, RN-005, RN-006

</body></html><!--EndFragment-->
</body>
</html># Requisitos Funcionais — Projeto THAF

## Sumário

- [[RF01 — Gestão de Ativos (Máquinas/Equipamentos)](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf01--gest%C3%A3o-de-ativos-m%C3%A1quinasequipamentos)](#rf01--gestão-de-ativos-máquinasequipamentos)
- [[RF02 — Controle de Ordens de Serviço (OS)](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf02--controle-de-ordens-de-servi%C3%A7o-os)](#rf02--controle-de-ordens-de-serviço-os)
- [[RF03 — Status de Técnicos e Mão de Obra](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf03--status-de-t%C3%A9cnicos-e-m%C3%A3o-de-obra)](#rf03--status-de-técnicos-e-mão-de-obra)
- [[RF04 — Controle de Peças e Estoque](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf04--controle-de-pe%C3%A7as-e-estoque)](#rf04--controle-de-peças-e-estoque)
- [[RF05 — Cronograma de Manutenção Preventiva](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf05--cronograma-de-manuten%C3%A7%C3%A3o-preventiva)](#rf05--cronograma-de-manutenção-preventiva)
- [[RF06 — Cadastrar Usuário](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf06--cadastrar-usu%C3%A1rio)](#rf06--cadastrar-usuário)
- [[RF07 — Deletar Usuário](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf07--deletar-usu%C3%A1rio)](#rf07--deletar-usuário)
- [[RF08 — Listar Usuários](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf08--listar-usu%C3%A1rios)](#rf08--listar-usuários)
- [[RF09 — Atualizar Usuário](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf09--atualizar-usu%C3%A1rio)](#rf09--atualizar-usuário)
- [[RF10 — Solicitação de Compras de Materiais](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf10--solicita%C3%A7%C3%A3o-de-compras-de-materiais)](#rf10--solicitação-de-compras-de-materiais)
- [[RF11 — Registro de Avaria e Quebra de Ferramentas](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf11--registro-de-avaria-e-quebra-de-ferramentas)](#rf11--registro-de-avaria-e-quebra-de-ferramentas)
- [[RF12 — Gestão de Turmas e Alocação Acadêmica](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf12--gest%C3%A3o-de-turmas-e-aloca%C3%A7%C3%A3o-acad%C3%AAmica)](#rf12--gestão-de-turmas-e-alocação-acadêmica)
- [[RF13 — Validação Técnica e Encerramento de O.S.](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rf13--valida%C3%A7%C3%A3o-t%C3%A9cnica-e-encerramento-de-os)](#rf13--validação-técnica-e-encerramento-de-os)
- [[Tabela Resumo](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#tabela-resumo)](#tabela-resumo)

---

## RF01 — Gestão de Ativos (Máquinas/Equipamentos)

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve permitir o cadastro, edição, visualização e inativação de ativos (máquinas e equipamentos), mantendo o histórico de manutenção e características técnicas |
| **Prioridade** | ✅ Essencial |
| **Atores** | Gerente, Coordenador |
| **Requisitos Associados** | RF02, RF05, RN-004, RN-005, RN-006 |

---

## RF02 — Controle de Ordens de Serviço (OS)

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve permitir a abertura, acompanhamento, atualização e encerramento de Ordens de Serviço para manutenções corretivas ou preventivas |
| **Prioridade** | ✅ Essencial |
| **Atores** | Supervisor, Técnico |
| **Requisitos Associados** | RF01, RF03, RF04, RN-007, RN-008, RN-010, RN-012, RN-014 |

---

## RF03 — Status de Técnicos e Mão de Obra

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve rastrear e exibir a disponibilidade, carga de trabalho e o status atual dos técnicos (ex: em atendimento, disponível, ausente) |
| **Prioridade** | ⚙️ Importante |
| **Atores** | Coordenador, Supervisor |
| **Requisitos Associados** | RF02, RN-007, RN-008 |

---

## RF04 — Controle de Peças e Estoque

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve gerenciar o estoque de peças de reposição, registrando entradas, saídas e gerando alertas de estoque mínimo para as OS |
| **Prioridade** | ✅ Essencial |
| **Atores** | Gerente, Técnico |
| **Requisitos Associados** | RF02, RN-009, RN-010, RN-011, RN-012 |

---

## RF05 — Cronograma de Manutenção Preventiva

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve permitir a geração e gestão de um calendário automático ou manual para manutenções preventivas baseadas em tempo ou uso |
| **Prioridade** | ✅ Essencial |
| **Atores** | Coordenador, Gerente |
| **Requisitos Associados** | RF01, RF02, RN-006 |

---

## RF06 — Cadastrar Usuário

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve permitir a criação de novos usuários no sistema, atribuindo credenciais e perfis de acesso |
| **Prioridade** | ✅ Essencial |
| **Atores** | Gerente |
| **Requisitos Associados** | RF08, RF09, RN-002, RN-003 |

---

## RF07 — Deletar Usuário

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve permitir a remoção de um usuário |
| **Prioridade** | ⚙️ Importante |
| **Atores** | Gerente |
| **Requisitos Associados** | RF06, RF08, RN-003 |

---

## RF08 — Listar Usuários

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve exibir uma lista de todos os usuários cadastrados, permitindo filtragem por status e perfil |
| **Prioridade** | ✅ Essencial |
| **Atores** | Gerente |
| **Requisitos Associados** | RF06, RF07, RF09, RN-002 |

---

## RF09 — Atualizar Usuário

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve permitir a alteração das informações cadastrais, senha ou permissões de um usuário existente |
| **Prioridade** | ✅ Essencial |
| **Atores** | Gerente |
| **Requisitos Associados** | RF06, RF08, RN-002, RN-003 |

---

## RF10 — Solicitação de Compras de Materiais

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve permitir a emissão, acompanhamento de status e aprovação de requisições de compras para materiais, componentes e insumos não disponíveis em estoque |
| **Prioridade** | ✅ Essencial |
| **Atores** | Técnico, Supervisor, Coordenador |
| **Requisitos Associados** | RF04, RN-015 |

---

## RF11 — Registro de Avaria e Quebra de Ferramentas

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve possibilitar o registro formal de avarias ou quebras de itens do almoxarifado/ferramentaria, exigindo descrição detalhada e anexo de evidência fotográfica |
| **Prioridade** | ⚙️ Importante |
| **Atores** | Técnico, Supervisor |
| **Requisitos Associados** | RF04, RN-018 |

---

## RF12 — Gestão de Turmas e Alocação Acadêmica

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve permitir o cadastro de turmas de manutenção industrial e o vínculo de alunos e professores às atividades operacionais, solicitações e ordens de serviço |
| **Prioridade** | ⚙️ Importante |
| **Atores** | Coordenador, Gerente |
| **Requisitos Associados** | RF02, RF06, RN-021 |

---

## RF13 — Validação Técnica e Encerramento de O.S.

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve disponibilizar fluxo de validação e aceite técnico para que o professor ou supervisor responsável confirme a qualidade da intervenção e finalize formalmente a Ordem de Serviço |
| **Prioridade** | ✅ Essencial |
| **Atores** | Supervisor, Coordenador |
| **Requisitos Associados** | RF02, RN-020 |

---

## Tabela Resumo

| ID | Nome | Prioridade | Atores Principais |
|---|---|---|---|
| RF01 | Gestão de Ativos (Máquinas/Equipamentos) | Essencial | Gerente, Coordenador |
| RF02 | Controle de Ordens de Serviço (OS) | Essencial | Supervisor, Técnico |
| RF03 | Status de Técnicos e Mão de Obra | Importante | Coordenador, Supervisor |
| RF04 | Controle de Peças e Estoque | Essencial | Gerente, Técnico |
| RF05 | Cronograma de Manutenção Preventiva | Essencial | Coordenador, Gerente |
| RF06 | Cadastrar Usuário | Essencial | Gerente |
| RF07 | Deletar Usuário | Importante | Gerente |
| RF08 | Listar Usuários | Essencial | Gerente |
| RF09 | Atualizar Usuário | Essencial | Gerente |
| RF10 | Solicitação de Compras de Materiais | Essencial | Técnico, Supervisor, Coordenador |
| RF11 | Registro de Avaria e Quebra de Ferramentas | Importante | Técnico, Supervisor |
| RF12 | Gestão de Turmas e Alocação Acadêmica | Importante | Coordenador, Gerente |
| RF13 | Validação Técnica e Encerramento de O.S. | Essencial | Supervisor, Coordenador |