# Regras de Negócio

## RN-001 --- Cadastro e Mapeamento de Setores

**Descrição:** O sistema deve permitir o mapeamento físico e
departamental da indústria, garantindo a organização estrutural para a
correta alocação de ativos e equipes de trabalho.

**Prioridade:** ✅ Essencial\
**Atores:** Gestor, Coordenador, Professor, Aluno\
**Requisitos Associados:** RF01

------------------------------------------------------------------------

## RN-002 --- Controle de Usuários e Perfis de Carga

**Descrição:** O gerenciamento de colaboradores deve ser estritamente
parametrizado por cargos e perfis de sistema (coordenador, gestor,
professor, aluno).

**Prioridade:** ✅ Essencial\
**Atores:** Gestor, Coordenador, Professor, Aluno\
**Requisitos Associados:** RF06, RF08, RF09

------------------------------------------------------------------------

## RN-003 --- Auditoria e Segurança de Acessos (Logs)

**Descrição:** O sistema deve realizar o registro automatizado de todos
os acessos, monitorando IPs de origem, timestamps e o sucesso ou falha
da autenticação, a fim de garantir rastreabilidade e segurança da
informação.

**Prioridade:** ⚙️ Importante\
**Atores:** Gestor, Coordenador, Professor, Aluno\
**Requisitos Associados:** RF06, RF07, RF08, RF09

------------------------------------------------------------------------

## RN-004 --- Catalogação de Engenharia e Modelos

**Descrição:** Deve haver um repositório centralizado para o cadastro de
máquinas operacionais, contendo nome, tag de identificação única e setor
de alocação.

**Prioridade:** ✅ Essencial\
**Atores:** Gestor, Coordenador, Professor, Aluno\
**Requisitos Associados:** RF01

------------------------------------------------------------------------

## RN-005 --- Inventário de Chão de Fábrica e Rastreabilidade

**Descrição:** O sistema deve garantir a rastreabilidade individual de
equipamentos por meio de TAGs exclusivas e números de série, vinculando
cada máquina aos seus respectivos setores e localizações físicas.

**Prioridade:** ✅ Essencial\
**Atores:** Gestor, Coordenador, Professor, Aluno\
**Requisitos Associados:** RF01

------------------------------------------------------------------------

## RN-006 --- Monitoramento de Status Operacional

**Descrição:** Deve ser possível controlar e visualizar o estado
operacional atual de cada ativo (Operando, Manutenção, Parado, Crítico).

**Prioridade:** ✅ Essencial\
**Atores:** Gestor, Coordenador, Professor, Aluno\
**Requisitos Associados:** RF01, RF05

------------------------------------------------------------------------

## RN-007 --- Gestão de Ordens de Serviço (OS)

**Descrição:** O sistema deve gerenciar todo o ciclo de vida dos
chamados de manutenção, exigindo descrição detalhada da falha, registro
da data de abertura, acompanhamento de status e atribuição a um técnico
executor específico.

**Prioridade:** ✅ Essencial\
**Atores:** Gestor, Coordenador, Professor, Aluno\
**Requisitos Associados:** RF02, RF03

------------------------------------------------------------------------

## RN-008 --- Apontamento de Horas Lançadas

**Descrição:** É obrigatório o registro do tempo efetivo de atendimento
mediante o apontamento do horário exato de início e término de cada
intervenção mecânica na Ordem de Serviço.

**Prioridade:** ✅ Essencial\
**Atores:** Gestor, Coordenador, Professor, Aluno\
**Requisitos Associados:** RF02, RF03

------------------------------------------------------------------------

## RN-009 --- Controle de Estoque de Peças de Reposição

**Descrição:** O sistema deve realizar o controle quantitativo básico
das ferramentas, monitorando o saldo atual em relação ao estoque mínimo.

**Prioridade:** ✅ Essencial\
**Atores:** Gestor, Coordenador, Professor, Aluno\
**Requisitos Associados:** RF04

------------------------------------------------------------------------

## RN-010 --- Apropriação de Materiais na OS

**Descrição:** O fluxo de manutenção deve permitir o registro textual em
formato de log dos materiais e peças utilizados durante a execução da
Ordem de Serviço.

**Prioridade:** ✅ Essencial\
**Atores:** Gestor, Coordenador, Professor, Aluno\
**Requisitos Associados:** RF02, RF04

------------------------------------------------------------------------

## RN-011 --- Inventário e Conservação de Ferramental

**Descrição:** Deve existir um módulo dedicado ao cadastro das
ferramentas do almoxarifado, indicando dimensões, quantidades e
localização física nas gavetas.

**Prioridade:** ⚙️ Importante\
**Atores:** Gestor, Coordenador, Professor, Aluno\
**Requisitos Associados:** RF04, RF11

------------------------------------------------------------------------

## RN-012 --- Requisição e Solicitação de Compras

**Descrição:** O sistema deve permitir a abertura de solicitações de
compras para insumos e peças não disponíveis em estoque, contendo
especificações técnicas, justificativa, código SAP (se aplicável), anexo
de arquivos e fluxo de aprovação com acompanhamento de status (Não
Visualizado, Em Análise, Pedido em Andamento, Entregue).

**Prioridade:** ✅ Essencial\
**Atores:** Gestor, Coordenador, Professor, Aluno\
**Requisitos Associados:** RF04, RF05, RF10

------------------------------------------------------------------------

## RN-013 --- Plano e Calendário de Manutenção Preventiva

**Descrição:** O sistema deve possibilitar o agendamento periódico de
intervenções preventivas por ativo, definindo periodicidades (Diária,
Semanal, Quinzenal, Mensal, Semestral, Anual) e gerando automaticamente
os alertas ou ordens de serviço programadas na data prevista.

**Prioridade:** ✅ Essencial\
**Atores:** Gestor, Coordenador, Professor, Aluno\
**Requisitos Associados:** RF05

------------------------------------------------------------------------

## RN-014 --- Alerta Automático de Estoque Mínimo

**Descrição:** O sistema deve monitorar continuamente os saldos das
peças e ferramentas do almoxarifado, disparando alertas automáticos
pendentes sempre que a quantidade atual atingir ou for inferior ao
limite de estoque mínimo parametrizado.

**Prioridade:** ✅ Essencial\
**Atores:** Gestor, Coordenador, Professor, Aluno\
**Requisitos Associados:** RF04

------------------------------------------------------------------------

## RN-015 --- Registro de Avaria e Quebra de Ferramental

**Descrição:** É obrigatório o registro imediato de qualquer danos ou
quebra de item de ferramentaria, exigindo a identificação do usuário
declarante, descrição do ocorrido e anexação obrigatória de evidência
fotográfica para análise e liberação da gestão.

**Prioridade:** ⚙️ Importante\
**Atores:** Gestor, Coordenador, Professor, Aluno\
**Requisitos Associados:** RF04, RF11

------------------------------------------------------------------------

## RN-016 --- Classificação de Criticidade de Ativos e Tarefas

**Descrição:** Toda Ordem de Serviço deve ter sua criticidade (Baixa,
Média, Alta, Crítica) devidamente atribuída com base no grau de impacto
e necessidade operacional do equipamento no processo produtivo/oficina.

**Prioridade:** ✅ Essencial\
**Atores:** Gestor, Coordenador, Professor, Aluno\
**Requisitos Associados:** RF01, RF02

------------------------------------------------------------------------

## RN-017 --- Validação de Conclusão de Ordem de Serviço

**Descrição:** O encerramento definitivo de uma Ordem de Serviço
executada requer a validação formal e assinalamento de aceite por parte
de um responsável/supervisor/professor validador, garantindo a qualidade
técnica da intervenção realizada.

**Prioridade:** ✅ Essencial\
**Atores:** Gestor, Coordenador, Professor, Aluno\
**Requisitos Associados:** RF02, RF03, RF13

------------------------------------------------------------------------

## RN-018 --- Alocação Acadêmica e Gestão de Turmas

**Descrição:** O sistema deve permitir a vinculação de turmas de
formação e alunos às solicitações, ordens de serviço e planos
preventivos, assegurando o rastreamento pedagógico das atividades
práticas desempenhadas na oficina.

**Prioridade:** ⚙️ Importante\
**Atores:** Gestor, Coordenador, Professor, Aluno\
**Requisitos Associados:** RF12

------------------------------------------------------------------------
