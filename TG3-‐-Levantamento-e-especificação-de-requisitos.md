
## Integrantes

- Felipe Prioste Iraola - 10418916
- Gabriel Machado Palacios Muñoz - 10737221
- Giovane Zerbinato de Jesus - 10417013
- Lara Siqueira Goes Arthuso - 10444811
- Sabrina Miyazaki - 10723723

##  Sumário
- [1. Especificação de Requisitos](#2-especificação-de-requisitos)

---

## 1. Especificação de Requisitos

### Requisitos Funcionais

| Tipo de Requisito | Requisito | Prioridade |
|---|---|---|
| RF | O sistema deve permitir que o policial registre uma nova ocorrência, preenchendo tipo, data, local, descrição, envolvidos e evidências (imagens, documentos, vídeos). | Alta |
| RF | O sistema deve permitir que o delegado revise ocorrências registradas. | Alta |
| RF | O sistema deve permitir que o delegado consulte ocorrências registradas utilizando filtros de tipo, data, local, status e número de protocolo. | Alta |
| RF | O sistema deve permitir que o policial atualize os dados de uma ocorrência existente, desde que ela não esteja arquivada. | Alta |
| RF | O sistema deve permitir que o administrador gerencie os perfis de acesso e permissões de cada usuário. | Alta |
| RF | O sistema deve permitir que o delegado arquive ocorrências já resolvidas, mantendo o registro no sistema. | Média |
| RF | O sistema deve permitir anexar múltiplos arquivos em uma mesma ocorrência. | Média |

---

### Requisitos Não Funcionais

#### Segurança

| Tipo de Requisito | Requisito | Prioridade |
|---|---|---|
| RNF | O sistema deve exigir autenticação do usuário com nome e senha. | Alta |
| RNF | O sistema deve exigir autenticação com duplo fator de verificação. | Alta |
| RNF | O sistema deve bloquear a conta por 30 minutos após 5 tentativas de login malsucedidas. | Alta |
| RNF | O sistema deve registrar todas as ações realizadas, contendo data, hora, usuário e IP de origem. | Alta |
| RNF | O sistema deve armazenar todos os dados de ocorrências e informações pessoais utilizando criptografia. | Alta |
| RNF | O sistema deve registrar tentativas de acesso suspeitas. | Média |

---

#### Usabilidade

| Tipo de Requisito | Requisito | Prioridade |
|---|---|---|
| RNF | O sistema deve seguir diretrizes de acessibilidade, garantindo uso por pessoas com necessidades especiais. | Alta |
| RNF | O sistema deve permitir que novos usuários realizem um registro de ocorrência em até 10 minutos após o primeiro acesso. | Média |
| RNF | O sistema deve exibir mensagens de erro em linguagem objetiva, indicando o problema e a ação corretiva esperada. | Média |
| RNF | O sistema deve funcionar adequadamente em diferentes resoluções de tela. | Média |

---

#### Confiabilidade

| Tipo de Requisito | Requisito | Prioridade |
|---|---|---|
| RNF | O sistema deve estar disponível 24 horas por dia, 7 dias por semana, com uptime mínimo de 99,5% ao mês. | Alta |
| RNF | O sistema deve realizar backup automático a cada 4 horas. | Alta |
| RNF | O sistema, em caso de falha, deve retornar à operação em até 1 hora. | Alta |
| RNF | O sistema deve preservar os dados inseridos no formulário como rascunho em caso de falha. | Média |

---

#### Desempenho

| Tipo de Requisito | Requisito | Prioridade |
|---|---|---|
| RNF | O sistema deve concluir o registro de uma ocorrência em até 5 segundos após a confirmação do usuário. | Alta |
| RNF | O sistema deve suportar múltiplos usuários simultâneos sem perda perceptível de desempenho. | Alta |
| RNF | O sistema deve retornar o resultado da consulta de ocorrências  em até 3 segundos. | Média |
| RNF | O sistema deve realizar o upload de evidências em tempo adequado, informando o progresso ao usuário. | Média |

---

### Regras de Negócio


| - | Descrição |
|---|---|
| RN | Toda ocorrência registrada recebe automaticamente um número de protocolo único e sequencial. Esse número não pode ser alterado após a criação. |
| RN | O registro exige obrigatoriamente: tipo de ocorrência, data e hora do fato, local, descrição dos fatos e identificação do policial responsável. |
| RN | Uma ocorrência com status "Resolvida" não pode ser editada diretamente. Qualquer alteração deve ser solicitada ao delegado, que pode reabrir o registro mediante justificativa registrada. |
| RN | Ocorrências não podem ser excluídas do sistema. Apenas o delegado pode arquivá-las após resolução, mantendo o registro histórico. |
| RN | Cada ocorrência tem um policial responsável. A transferência de responsabilidade deve ser registrada formalmente no histórico da ocorrência. |
| RN | O delegado é o único responsável por validar e aprovar uma ocorrência antes de seu arquivamento. |
| RN | Cada ocorrência deve possuir um status (Ex: Pendente, Em análise, Resolvida), que deve ser atualizado conforme seu andamento. |