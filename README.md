<h1 align="center">👋 Olá, sou Raphael Bezerra</h1>

<p align="center">
  Operação de sistemas críticos de varejo com forte base em <strong>Oracle</strong>, integração aplicação ↔ banco e automação (Fluig / ERP).<br/>
  Foco em <strong>disponibilidade</strong>, <strong>confiabilidade</strong> e aderência ao negócio.
</p>

---

## 💻 Sobre mim

- 🎓 Formado em Análise e Desenvolvimento de Sistemas (Unama/PA) com pós-graduação em Engenharia de Software (Estácio de Sá/PA).
- 🧩 Atuei na ponte entre aplicação, suporte de fabricante e DBA externo: evidência, hipótese, validação em produção.
- 🛠️ Tecnologias: Oracle | SQL | MySQL | PostgreSQL | JavaScript | React | Node.js | Python | HTML5 | CSS3
- ☁️ Experiência com **TOTVS Fluig**, ERP varejo (RMS / PDV / Manager) e rotinas que tocam o banco em tempo real
- 📈 Em aprofundamento no eixo DBA (desempenho, backup/DR, operação de instâncias) e plataformas de middleware modernas
- 💡 Gosto de documentar o que aprendo e transformar incidente em runbook

---

## 🗄️ Administração de bancos de dados

Atuação prática em ambiente **Oracle** de varejo (movimento, carga, fiscal), com acompanhamento de **SQL Server** / **MySQL** em integrações e labs.

| Frente | O que faço / fiz |
|--------|------------------|
| **Oracle (produção)** | Leitura de `ORA-*`, locks/deadlocks, sessão, índices, rebuild, particionamento, Data Pump, modo de conexão (SHARED × DEDICATED), alinhamento com DBA parceiro |
| **Desempenho** | Investigar lentidão de carga/consulta, correlacionar app × banco, validar índice e jobs que impactam concorrência |
| **Integridade** | Ajustes SQL em massa com critério (ex.: datasets de auditoria/correção), consistência entre filiais e agendas |
| **SQL Server / MySQL** | Uso em aplicações e integrações; aprofundamento contínuo em administração, backup e HA |

**Como trabalho:** coletar evidência (log, AWR, sentença) → isolar causa (app × banco × job) → aplicar mudança controlada → confirmar estabilização.

---

## 🥇 Cases em produção (Oracle) — evidências de operação

Cases reais em help desk com fabricante + DBA Online, **sem vínculo de data**. Problema → ação → resultado.

### Deadlock / concorrência (`ORA-00060`)
- **Problema:** conflito ao aguardar recurso em insert de movimento; impacto em servidores de aplicação.
- **Ação:** acompanhamento com suporte e DBA; rebuild de tabelas de movimento; mudança de conexão **SHARED → DEDICATED** (reduzir concorrência entre serviços); ajuste de tempos de jobs de processamento.
- **Resultado:** estabilização do fluxo de movimento e encerramento do incidente.

### Locks em produção + AWR
- **Problema:** locks recorrentes; profile de sessões no limite; disputa significativa em índice; queda de serviços.
- **Ação:** análise com plantão DBA (AWR / waits); identificação de JOB de rebuild gerando lock TM; recriação do JOB com cláusula **ONLINE**; recriação de índices sinalizados.
- **Resultado:** redução dos eventos de lock e retomada estável da rotina de movimento/notas.

### Índices sob demanda (DBA → fabricante)
- **Problema:** locks após instabilidade (ex.: falha elétrica) com empilhamento de sessões.
- **Ação:** encaminhar sugestões de índices do DBA ao fabricante; validar scripts de verificação de banco; alinhar inclusão com desenvolvimento.
- **Resultado:** trilha formal de hardening de índices e menos reincidência de contenção.

### Lock em UPDATE/INSERT crítico
- **Problema:** sentença de controle fiscal travando o banco.
- **Ação:** evidência da sentença + criação de índice apontado pelo DBA.
- **Resultado:** UPDATE deixou de causar lock.

### Particionamento / Data Pump
- **Problema:** necessidade de particionar tabelas e viabilizar export/migração.
- **Ação:** alinhar homologação do ERP com particionamento Oracle e parceiro DBA.
- **Resultado:** caminho técnico definido para migração sem quebrar a aplicação (mesmos nomes lógicos de tabela).

### Outros `ORA-*` tratados na operação
`ORA-12516` / `ORA-12520` (listener/sessões) · `ORA-00001` (PK) · `ORA-01438` / `ORA-12899` (precisão/tamanho) · `ORA-00904` (objeto inválido) · cursor/sessão em consultas de mercadoria · plano de backup de carga · otimização de geração de cargas PDV.

---

## 🧩 Aplicação, middleware e integração

Espelho do que a operação corporativa exige: **não só o banco**, mas o caminho até ele.

| Área | Experiência |
|------|-------------|
| **Servidores de aplicação** | Ambientes Manager / Mirage / Apache em varejo: logs, serviços agendados, timeout, release em PROD, correlação app ↔ Oracle |
| **Implantação em produção** | Promoção de versão (Manager, módulo PDV, ZUP), janela, validação pós-deploy, rollback operacional com fabricante |
| **Integração & mensageria (visão prática)** | Filas e jobs de movimento/NF-e, reprocessamento, sincronismo PDV ↔ retaguarda; base conceitual para **IBM MQ** / **Kafka** |
| **Plataformas de processo** | **TOTVS Fluig** (datasets, workflows, widgets) integrados a ERP/SQL |
| **OpenShift / OCI / GitOps** | Em estudo estruturado (containers, OCI, GitLab, Jenkins, Argo CD) — honestidade: não invento produção onde ainda não opereí |

**Diferencial:** leio o erro na aplicação **e** no banco. Isso acelera o diagnóstico quando middleware, job e Oracle competem pelo mesmo recurso.

---

## 🔧 Tecnologias

![Oracle](https://img.shields.io/badge/-Oracle-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![SQL Server](https://img.shields.io/badge/-SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/-React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/-Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![HTML5](https://img.shields.io/badge/-HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/-CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

---

## 📌 Projetos em destaque

| Projeto | Descrição | Tecnologias |
|--------|------------|-------------|
| [AJUSTE VATCAIXA](https://github.com/devraphaelbezerra/ajuste-VATCAIXA) | Auditoria e correção automatizada (SQL) garantindo consistência no banco RMS. | Fluig Dataset, JavaScript, SQL, TOTVS RMS |
| [ERP-versioning-test-suite](https://github.com/devraphaelbezerra/ERP-versioning-test-suite-PDV-x-Web-Manager-x-NFC-e) | Roteiro de testes pós-exportação *codfon*: estabilidade PDV × Manager × NF-e. | PDV Zanthus, Web Manager, NF-e/NFC-e, QA |
| [DESOSSA.md](https://github.com/devraphaelbezerra/DESOSSA.md) | Emissão de NF de transferência entre agendas RMS via API, consistência no banco. | Fluig Dataset, API REST, JavaScript, RMS |
| [MONTAGEM_DE_MOVEIS](https://github.com/devraphaelbezerra/MONTAGEM_DE_MOVEIS) | Workflow de montagem de móveis no Fluig (agendamento → conclusão). | TOTVS Fluig, JavaScript, BPM |
| [USO E CONSUMO](https://github.com/devraphaelbezerra/Uso-e-Consumo) | Solicitação digital entre setores com fluxo, fiscal e aprovação. | Fluig ECM, BPMN, JavaScript |
| [BLITZ DE VALIDADE](https://github.com/devraphaelbezerra/Blitz-de-Validade) | Fiscalização de validade via mobile + alertas aos compradores. | Fluig ECM, Dataset, API REST |
| [AUDITORIA RECEBIMENTO CARGAS P.A.R](https://github.com/devraphaelbezerra/Auditoria-Recebimento-Cargas-P.A.R) | Monitoramento PAR no depósito (WMS) com alertas. | Fluig Widget, RMS, SQL |
| [DATASET DOBRA AUTOMÁTICA](https://github.com/devraphaelbezerra/ds_dobra_automatica_onSync) | Contorno de falha na dobra automática RMS via API. | Fluig Dataset, API REST, RMS |
| [Trocas entre lojas](https://github.com/devraphaelbezerra/Troca-s-de-Outra-s-Loja-s-) | Trocas em filial diferente da origem: estoque × agenda fiscal. | TOTVS RMS, Fluig, Integração |

---

## 📫 Entre em contato

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-blue?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/raphaelbezerra-staffdevops/)
[![Email](https://img.shields.io/badge/-Email-c14438?style=flat-square&logo=gmail&logoColor=white)](mailto:raphael.b.couto@gmail.com)

---

⭐ Obrigado por visitar meu perfil!
