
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
| RF | O policial pode registrar uma nova ocorrência, preenchendo tipo, data, local, descrição, envolvidos e evidências (imagens, documentos, vídeos). | Alta |
| RF | O policial pode anexar evidências (imagens, documentos e vídeos) a uma ocorrência. | Alta |
| RF | O delegado pode revisar ocorrências registradas, adicionando observações e definindo o próximo passo. | Alta |
| RF | O policial pode consultar ocorrências registradas utilizando filtros de tipo, data, local, status e número de protocolo. | Alta |
| RF | O policial pode atualizar os dados de uma ocorrência existente, desde que ela não esteja arquivada. | Alta |
| RF | O administrador pode editar, ativar e desativar usuários do sistema. | Alta |
| RF | O administrador pode gerenciar os perfis de acesso e permissões de cada usuário. | Alta |
| RF | O delegado pode arquivar ocorrências já resolvidas, mantendo o registro no sistema. | Média |

---

### Requisitos Não Funcionais

#### Segurança

| Tipo de Requisito | Requisito | Prioridade |
|---|---|---|
| RNF | Toda utilização requer autenticação do usuário com nome e senha. Sessões inativas por mais de 30 minutos são encerradas automaticamente. | Alta |
| RNF | Para usuários com perfil de Administrador, a autenticação deve ser realizada utilizando duplo fator de verificação. | Alta |
| RNF | Após 5 tentativas de login malsucedidas, a conta é bloqueada por 30 minutos. | Alta |
| RNF | Todas as ações realizadas no sistema devem ser registradas, contendo data, hora, usuário e IP de origem. | Alta |
| RNF | Por questões de segurança, o usuário deve realizar autenticação com duplo fator ao acessar funcionalidades administrativas. | Alta |
| RNF | Todos os dados de ocorrências e informações pessoais devem ser armazenados com criptografia. A comunicação deve utilizar protocolo seguro. | Alta |

---

#### Usabilidade

| Tipo de Requisito | Requisito | Prioridade |
|---|---|---|
| RNF | Novos usuários devem conseguir realizar um registro de ocorrência em até 10 minutos após o primeiro acesso. | Alta |
| RNF | Todas as mensagens de erro devem ser redigidas em linguagem objetiva, indicando o problema e a ação corretiva esperada. | Alta |
| RNF | O sistema deve funcionar adequadamente em diferentes resoluções de tela. | Média |
| RNF | A interface deve seguir as diretrizes, garantindo acessibilidade para usuários com necessidades especiais. | Média |

---

#### Confiabilidade

| Tipo de Requisito | Requisito | Prioridade |
|---|---|---|
| RNF | O sistema deve estar disponível 24 horas por dia, 7 dias por semana, com uptime mínimo de 99,5% ao mês. | Alta |
| RNF | O sistema deve realizar backup automático a cada 4 horas. | Alta |
| RNF | Em caso de falha, o sistema deve retornar à operação em até 2 horas, com perda máxima tolerada de 4 horas de dados. | Alta |
| RNF | Em caso de falha durante o preenchimento de um formulário, os dados inseridos devem ser preservados como rascunho. | Média |

---

#### Desempenho

| Tipo de Requisito | Requisito | Prioridade |
|---|---|---|
| RNF | O registro de uma ocorrência deve ser concluído pelo sistema em até 5 segundos após a confirmação do usuário. | Alta |

---

### Regras de Negócio


| - | Descrição |
|---|---|
| RN | Toda ocorrência registrada recebe automaticamente um número de protocolo único e sequencial. Esse número não pode ser alterado após a criação. |
| RN| O registro exige obrigatoriamente: tipo de ocorrência, data e hora do fato, local, descrição dos fatos e identificação do policial responsável. |
| RN| Uma ocorrência com status "Aprovada" não pode ser editada diretamente. Qualquer alteração deve ser solicitada ao delegado, que pode reabrir o registro mediante justificativa registrada. |
| RN | Ocorrências não podem ser excluídas do sistema. Apenas o delegado pode arquivá-las após resolução, mantendo o registro histórico. |
| RN | Cada ocorrência tem um policial responsável. A transferência de responsabilidade deve ser registrada formalmente no histórico da ocorrência. |
