# Requisitos Funcionais

## RF01 — Gestão de Ativos (Máquinas/Equipamentos)

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve permitir o cadastro, edição, visualização e inativação de ativos (máquinas e equipamentos), mantendo o histórico de manutenção e características técnicas. |
| **Prioridade** | ✅ Essencial |
| **Atores** | Gestor, Coordenador, Professor, Aluno |
| **Requisitos Associados** | RF02, RF05, RN-001, RN-004, RN-005, RN-006, RN-016 |

---

## RF02 — Controle de Ordens de Serviço (OS)

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve permitir a abertura, acompanhamento, atualização e encerramento de Ordens de Serviço para manutenções corretivas ou preventivas. |
| **Prioridade** | ✅ Essencial |
| **Atores** | Gestor, Coordenador, Professor, Aluno |
| **Requisitos Associados** | RF01, RF03, RF04, RN-007, RN-008, RN-010, RN-016, RN-017 |

---

## RF03 — Status de Técnicos e Mão de Obra

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve rastrear e exibir a disponibilidade, carga de trabalho e o status atual dos técnicos (ex: em atendimento, disponível, ausente). |
| **Prioridade** | ⚙️ Importante |
| **Atores** | Gestor, Coordenador, Professor, Aluno |
| **Requisitos Associados** | RF02, RN-007, RN-008, RN-017 |

---

## RF04 — Controle de Peças e Estoque

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve gerenciar o estoque de peças de reposição, registrando entradas, saídas e gerando alertas de estoque mínimo para as OS. |
| **Prioridade** | ✅ Essencial |
| **Atores** | Gestor, Coordenador, Professor, Aluno |
| **Requisitos Associados** | RF02, RN-009, RN-010, RN-011, RN-012, RN-014, RN-015 |

---

## RF05 — Cronograma de Manutenção Preventiva

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve permitir a geração e gestão de um calendário automático ou manual para manutenções preventivas baseadas em tempo ou uso. |
| **Prioridade** | ✅ Essencial |
| **Atores** | Gestor, Coordenador, Professor, Aluno |
| **Requisitos Associados** | RF01, RF02, RN-006, RN-012, RN-013 |

---

## RF06 — Cadastrar Usuário

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve permitir a criação de novos usuários no sistema, atribuindo credenciais e perfis de acesso. |
| **Prioridade** | ✅ Essencial |
| **Atores** | Gestor, Coordenador, Professor, Aluno |
| **Requisitos Associados** | RF08, RF09, RN-002, RN-003 |

---

## RF07 — Deletar Usuário

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve permitir a remoção de um usuário. |
| **Prioridade** | ⚙️ Importante |
| **Atores** | Gestor, Coordenador, Professor, Aluno |
| **Requisitos Associados** | RF06, RF08, RN-003 |

---

## RF08 — Listar Usuários

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve exibir uma lista de todos os usuários cadastrados, permitindo filtragem por status e perfil. |
| **Prioridade** | ✅ Essencial |
| **Atores** | Gestor, Coordenador, Professor, Aluno |
| **Requisitos Associados** | RF06, RF07, RF09, RN-002, RN-003 |

---

## RF09 — Atualizar Usuário

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve permitir a alteração das informações cadastrais, senha ou permissões de um usuário existente. |
| **Prioridade** | ✅ Essencial |
| **Atores** | Gestor, Coordenador, Professor, Aluno |
| **Requisitos Associados** | RF06, RF08, RN-002, RN-003 |

---

## RF10 — Solicitação de Compras de Materiais

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve permitir a emissão, acompanhamento de status e aprovação de requisições de compras para materiais, componentes e insumos não disponíveis em estoque. |
| **Prioridade** | ✅ Essencial |
| **Atores** | Gestor, Coordenador, Professor, Aluno |
| **Requisitos Associados** | RF04, RN-012 |

---

## RF11 — Registro de Avaria e Quebra de Ferramentas

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve possibilitar o registro formal de avarias ou quebras de itens do almoxarifado/ferramentaria, exigindo descrição detalhada e anexo de evidência fotográfica. |
| **Prioridade** | ⚙️ Importante |
| **Atores** | Gestor, Coordenador, Professor, Aluno |
| **Requisitos Associados** | RF04, RN-011, RN-015 |

---

## RF12 — Gestão de Turmas e Alocação Acadêmica

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve permitir o cadastro de turmas de manutenção industrial e o vínculo de alunos e professores às atividades operacionais, solicitações e ordens de serviço. |
| **Prioridade** | ⚙️ Importante |
| **Atores** | Gestor, Coordenador, Professor, Aluno |
| **Requisitos Associados** | RF02, RF06, RN-018 |

---

## RF13 — Validação Técnica e Encerramento de O.S.

| Campo | Detalhe |
|---|---|
| **Descrição** | O sistema deve disponibilizar fluxo de validação e aceite técnico para que o professor ou supervisor responsável confirme a qualidade da intervenção e finalize formalmente a Ordem de Serviço. |
| **Prioridade** | ✅ Essencial |
| **Atores** | Gestor, Coordenador, Professor, Aluno |
| **Requisitos Associados** | RF02, RN-017 |

---
