<h1 align="center">👋 Olá, sou Raphael Bezerra</h1>

<p align="center">
  Trabalho com sistemas de varejo (ERP, PDV, Fluig) e com o que costuma quebrar no meio do caminho:<br/>
  <strong>Oracle</strong>, servidor de aplicação e integração entre loja e retaguarda.
</p>

---

## 💻 Sobre mim

- 🎓 ADS (Unama/PA) e pós em Engenharia de Software (Estácio/PA)
- Passei anos no dia a dia de supermercado/atacado: chamado com fabricante, plantão com DBA e deploy em horário de loja
- Stack que uso de verdade: Oracle, SQL, MySQL, PostgreSQL, JavaScript, React, Node, Python
- Fluig + RMS/PDV/Manager — muita coisa que escrevi bate direto no banco
- Estou reforçando o lado DBA (performance, backup, instância) e olhando OpenShift, OCI e mensageria com mais calma
- Belém/PA

---

## 🗄️ Banco de dados

Oracle em produção de varejo (movimento, carga, fiscal). SQL Server e MySQL aparecem mais em integração e estudo.

No Oracle já peguei de rotina:
- erro `ORA-*`, lock, deadlock, sessão estourada
- índice, rebuild, particionamento, Data Pump
- troca de conexão SHARED → DEDICATED quando serviço competia entre si
- sentenças lentas de carga/consulta e job batendo na mesma tabela

Jeito de trabalhar: log + AWR/sentença → ver se é app, banco ou job → mudar com cuidado → olhar se parou de repetir.

---

## 🥇 Alguns casos reais (Oracle)

Atuei com suporte do fabricante (Zanthus) e DBA Online. Sem data de propósito.

**Deadlock `ORA-00060` no movimento**  
Insert travando servidor. Rebuild nas tabelas de movimento, SHARED → DEDICATED e ajuste nos tempos do Mirage. Depois disso o erro sumiu.

**Lock em produção**  
Sessão no limite, AWR com wait alto de lock, job de rebuild gerando lock TM. Recriamos o job com `ONLINE` e índices que o DBA apontou. Banco parou de derrubar o serviço.

**Índice pedido pelo DBA**  
Depois de uma queda (falha elétrica / sessão empilhada), montei o chamado com as sugestões de índice e validei o `verifica banco` com o fabricante.

**UPDATE/INSERT de NF travando**  
Mandei a sentença; DBA criou índice em `TAB_CONTROLE_NFE`. Lock acabou.

**Particionamento / Data Pump**  
Alinhei com fabricante e DBA se o ERP aguentava tabela particionada na migração (aplicação continua no mesmo nome de tabela).

Também já abri e fechei: `ORA-12516`, `ORA-12520`, `ORA-00001`, `ORA-01438`, `ORA-12899`, `ORA-00904`, cursor em `tab_mercadoria`, backup de carga REST e carga PDV lenta.

---

## 🧩 Aplicação e middleware

Não fico só no SQL. No varejo o problema quase sempre começa no Manager/Mirage/Apache e termina no Oracle.

- **Servidor de aplicação:** log, serviço agendado, timeout, release, ver se o erro é PHP/serviço ou banco
- **Produção:** subir Manager, módulo PDV, ZUP; testar depois; falar com o fabricante se precisar voltar
- **Integração:** job de movimento/NF-e, reprocessar, PDV ↔ retaguarda (base boa pra depois entrar em MQ/Kafka de verdade)
- **Fluig:** dataset, workflow, widget falando com ERP/SQL
- **OpenShift, OCI, GitLab, Jenkins, Argo CD:** estudando — ainda não opero isso em produção

Se o middleware e o Oracle brigam pelo mesmo recurso, costumo olhar os dois lados.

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

## 📌 Projetos

| Projeto | Descrição | Stack |
|--------|------------|-------|
| [ajuste-VATCAIXA](https://github.com/devraphaelbezerra/ajuste-VATCAIXA) | Dataset que audita e corrige VATCAIXA no RMS (SQL). | Fluig, JS, SQL |
| [ERP-versioning-test-suite](https://github.com/devraphaelbezerra/ERP-versioning-test-suite-PDV-x-Web-Manager-x-NFC-e) | Checklist pós-`codfon`: PDV × Manager × NF-e. | Zanthus, QA |
| [DESOSSA.md](https://github.com/devraphaelbezerra/DESOSSA.md) | NF de transferência entre agendas RMS (API Visual Mix). | Fluig, API, RMS |
| [MONTAGEM_DE_MOVEIS](https://github.com/devraphaelbezerra/MONTAGEM_DE_MOVEIS) | Fluxo de montagem de móveis no Fluig. | Fluig, JS |
| [Uso-e-Consumo](https://github.com/devraphaelbezerra/Uso-e-Consumo) | Pedido entre setores no lugar do formulário de papel. | Fluig, BPMN |
| [Blitz-de-Validade](https://github.com/devraphaelbezerra/Blitz-de-Validade) | Validade na gôndola pelo celular + alerta pro comprador. | Fluig, API |
| [Auditoria-Recebimento-Cargas-P.A.R](https://github.com/devraphaelbezerra/Auditoria-Recebimento-Cargas-P.A.R) | Acompanha PAR no depósito (WMS). | Fluig, SQL, RMS |
| [ds_dobra_automatica_onSync](https://github.com/devraphaelbezerra/ds_dobra_automatica_onSync) | Contorna falha da dobra automática no RMS. | Fluig, API |
| [Troca-s-de-Outra-s-Loja-s-](https://github.com/devraphaelbezerra/Troca-s-de-Outra-s-Loja-s-) | Troca feita em outra loja: estoque × agenda. | Fluig, RMS |

---

## 📫 Contato

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-blue?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/raphaelbezerra-staffdevops/)
[![Email](https://img.shields.io/badge/-Email-c14438?style=flat-square&logo=gmail&logoColor=white)](mailto:raphael.b.couto@gmail.com)
