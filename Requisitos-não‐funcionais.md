<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Requisitos Não-Funcionais — Projeto THAF</h1>
<h2>Sumário</h2>
<ul>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rnf01--tecnologia-de-banco-de-dados">RNF01 — Tecnologia de Banco de Dados</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rnf02--integridade-e-consist%C3%AAncia-de-dados">RNF02 — Integridade e Consistência de Dados</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rnf03--seguran%C3%A7a-e-criptografia">RNF03 — Segurança e Criptografia</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rnf04--portabilidade-e-linguagem">RNF04 — Portabilidade e Linguagem</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rnf05--rastreabilidade-auditoria">RNF05 — Rastreabilidade (Auditoria)</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rnf06--tempo-de-resposta">RNF06 — Tempo de Resposta</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rnf07--concorr%C3%AAncia-de-dados">RNF07 — Concorrência de Dados</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rnf08--mascaramento-de-dados">RNF08 — Mascaramento de Dados</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rnf09--feedback-de-opera%C3%A7%C3%A3o">RNF09 — Feedback de Operação</a></li>
<li><a href="https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#tabela-resumo">Tabela Resumo</a></li>
</ul>
<hr>
<h2>RNF01 — Tecnologia de Banco de Dados</h2>
<p><strong>Descrição:</strong> A persistência dos dados deve ser feita em um Sistema Gerenciador de Banco de Dados (SGBD) Relacional compatível com sintaxe MySQL/MariaDB (devido ao uso de <code>AUTO_INCREMENT</code>, <code>ENUM</code>, <code>BIGINT</code> e <code>TIMESTAMP</code>).</p>
<p><strong>Categoria:</strong> Compatibilidade / Infraestrutura de Dados</p>
<hr>
<h2>RNF02 — Integridade e Consistência de Dados</h2>
<p><strong>Descrição:</strong> O banco de dados deve impor restrições rígidas de integridade referencial (<code>FOREIGN KEY</code> com <code>ON DELETE RESTRICT</code> e <code>ON UPDATE CASCADE</code>) e validações de regras de negócio em nível de banco (<code>CHECK constraints</code> para impedir estoque ou custos negativos).</p>
<p><strong>Categoria:</strong> Integridade de Dados</p>
<hr>
<h2>RNF03 — Segurança e Criptografia</h2>
<p><strong>Descrição:</strong> O sistema deve possuir suporte à criptografia/hashing de senhas na aplicação antes de salvá-las no banco de dados (previsto pelo campo <code>senha VARCHAR(255)</code>).</p>
<p><strong>Categoria:</strong> Segurança</p>
<hr>
<h2>RNF04 — Portabilidade e Linguagem</h2>
<p><strong>Descrição:</strong> A lógica de controle do sistema deve ser desenvolvida em Python 3, garantindo portabilidade para execução em diferentes sistemas operacionais (Windows, Linux, macOS), desde que possuam o interpretador instalado.</p>
<p><strong>Categoria:</strong> Portabilidade</p>
<hr>
<h2>RNF05 — Rastreabilidade (Auditoria)</h2>
<p><strong>Descrição:</strong> Toda tentativa de acesso e operação crítica no sistema deve registrar obrigatoriamente metadados de segurança, incluindo carimbo de data/hora (timestamp) e o IP de origem do terminal solicitante.</p>
<p><strong>Categoria:</strong> Segurança / Auditoria</p>
<hr>
<h2>RNF06 — Tempo de Resposta</h2>
<p><strong>Descrição:</strong> O sistema deve processar e responder a requisições de consulta simples em menos de 2 segundos sob condições normais de uso.</p>
<p><strong>Categoria:</strong> Desempenho</p>
<hr>
<h2>RNF07 — Concorrência de Dados</h2>
<p><strong>Descrição:</strong> O SGBD deve suportar no mínimo 20 conexões simultâneas ativas sem degradação perceptível de desempenho.</p>
<p><strong>Categoria:</strong> Desempenho / Escalabilidade</p>
<hr>
<h2>RNF08 — Mascaramento de Dados</h2>
<p><strong>Descrição:</strong> Dados sensíveis exibidos em tela (como partes do CPF ou tokens) devem ser parcialmente ocultados para usuários sem privilégios de administrador.</p>
<p><strong>Categoria:</strong> Segurança / Privacidade</p>
<hr>
<h2>RNF09 — Feedback de Operação</h2>
<p><strong>Descrição:</strong> O sistema deve fornecer confirmações visuais imediatas para operações de escrita (sucesso ou falha ao salvar/deletar) para evitar cliques duplos do usuário.</p>
<p><strong>Categoria:</strong> Usabilidade</p>
<hr>
<h2>Tabela Resumo</h2>

ID | Nome | Categoria
-- | -- | --
RNF01 | Tecnologia de Banco de Dados | Compatibilidade / Infraestrutura de Dados
RNF02 | Integridade e Consistência de Dados | Integridade de Dados
RNF03 | Segurança e Criptografia | Segurança
RNF04 | Portabilidade e Linguagem | Portabilidade
RNF05 | Rastreabilidade (Auditoria) | Segurança / Auditoria
RNF06 | Tempo de Resposta | Desempenho
RNF07 | Concorrência de Dados | Desempenho / Escalabilidade
RNF08 | Mascaramento de Dados | Segurança / Privacidade
RNF09 | Feedback de Operação | Usabilidade

</body></html><!--EndFragment-->
</body>
</html># Requisitos Não-Funcionais — Projeto THAF

## Sumário

- [[RNF01 — Tecnologia de Banco de Dados](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rnf01--tecnologia-de-banco-de-dados)](#rnf01--tecnologia-de-banco-de-dados)
- [[RNF02 — Integridade e Consistência de Dados](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rnf02--integridade-e-consist%C3%AAncia-de-dados)](#rnf02--integridade-e-consistência-de-dados)
- [[RNF03 — Segurança e Criptografia](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rnf03--seguran%C3%A7a-e-criptografia)](#rnf03--segurança-e-criptografia)
- [[RNF04 — Portabilidade e Linguagem](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rnf04--portabilidade-e-linguagem)](#rnf04--portabilidade-e-linguagem)
- [[RNF05 — Rastreabilidade (Auditoria)](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rnf05--rastreabilidade-auditoria)](#rnf05--rastreabilidade-auditoria)
- [[RNF06 — Tempo de Resposta](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rnf06--tempo-de-resposta)](#rnf06--tempo-de-resposta)
- [[RNF07 — Concorrência de Dados](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rnf07--concorr%C3%AAncia-de-dados)](#rnf07--concorrência-de-dados)
- [[RNF08 — Mascaramento de Dados](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rnf08--mascaramento-de-dados)](#rnf08--mascaramento-de-dados)
- [[RNF09 — Feedback de Operação](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#rnf09--feedback-de-opera%C3%A7%C3%A3o)](#rnf09--feedback-de-operação)
- [[Tabela Resumo](https://claude.ai/chat/ef08a4d4-b4b0-4ece-9d97-f831ef187de1#tabela-resumo)](#tabela-resumo)

---

## RNF01 — Tecnologia de Banco de Dados

**Descrição:** A persistência dos dados deve ser feita em um Sistema Gerenciador de Banco de Dados (SGBD) Relacional compatível com sintaxe MySQL/MariaDB (devido ao uso de `AUTO_INCREMENT`, `ENUM`, `BIGINT` e `TIMESTAMP`).

**Categoria:** Compatibilidade / Infraestrutura de Dados

---

## RNF02 — Integridade e Consistência de Dados

**Descrição:** O banco de dados deve impor restrições rígidas de integridade referencial (`FOREIGN KEY` com `ON DELETE RESTRICT` e `ON UPDATE CASCADE`) e validações de regras de negócio em nível de banco (`CHECK constraints` para impedir estoque ou custos negativos).

**Categoria:** Integridade de Dados

---

## RNF03 — Segurança e Criptografia

**Descrição:** O sistema deve possuir suporte à criptografia/hashing de senhas na aplicação antes de salvá-las no banco de dados (previsto pelo campo `senha VARCHAR(255)`).

**Categoria:** Segurança

---

## RNF04 — Portabilidade e Linguagem

**Descrição:** A lógica de controle do sistema deve ser desenvolvida em Python 3, garantindo portabilidade para execução em diferentes sistemas operacionais (Windows, Linux, macOS), desde que possuam o interpretador instalado.

**Categoria:** Portabilidade

---

## RNF05 — Rastreabilidade (Auditoria)

**Descrição:** Toda tentativa de acesso e operação crítica no sistema deve registrar obrigatoriamente metadados de segurança, incluindo carimbo de data/hora (timestamp) e o IP de origem do terminal solicitante.

**Categoria:** Segurança / Auditoria

---

## RNF06 — Tempo de Resposta

**Descrição:** O sistema deve processar e responder a requisições de consulta simples em menos de 2 segundos sob condições normais de uso.

**Categoria:** Desempenho

---

## RNF07 — Concorrência de Dados

**Descrição:** O SGBD deve suportar no mínimo 20 conexões simultâneas ativas sem degradação perceptível de desempenho.

**Categoria:** Desempenho / Escalabilidade

---

## RNF08 — Mascaramento de Dados

**Descrição:** Dados sensíveis exibidos em tela (como partes do CPF ou tokens) devem ser parcialmente ocultados para usuários sem privilégios de administrador.

**Categoria:** Segurança / Privacidade

---

## RNF09 — Feedback de Operação

**Descrição:** O sistema deve fornecer confirmações visuais imediatas para operações de escrita (sucesso ou falha ao salvar/deletar) para evitar cliques duplos do usuário.

**Categoria:** Usabilidade

---

## Tabela Resumo

| ID | Nome | Categoria |
|---|---|---|
| RNF01 | Tecnologia de Banco de Dados | Compatibilidade / Infraestrutura de Dados |
| RNF02 | Integridade e Consistência de Dados | Integridade de Dados |
| RNF03 | Segurança e Criptografia | Segurança |
| RNF04 | Portabilidade e Linguagem | Portabilidade |
| RNF05 | Rastreabilidade (Auditoria) | Segurança / Auditoria |
| RNF06 | Tempo de Resposta | Desempenho |
| RNF07 | Concorrência de Dados | Desempenho / Escalabilidade |
| RNF08 | Mascaramento de Dados | Segurança / Privacidade |
| RNF09 | Feedback de Operação | Usabilidade |