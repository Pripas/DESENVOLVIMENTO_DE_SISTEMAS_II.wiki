
## Integrantes

- Felipe Prioste Iraola - 10418916
- Gabriel Machado Palacios Muñoz - 10737221
- Giovane Zerbinato de Jesus - 10417013
- Lara Siqueira Goes Arthuso - 10444811
- Sabrina Miyazaki - 10723723

# TG3 – Levantamento e Especificação de Requisitos

---

##Sumário

- [1. Levantamento de Requisitos](#1-levantamento-de-requisitos)
  - [1.1 Levantamento inicial (individual)](#11-levantamento-inicial-individual)
  - [1.2 Levantamento consolidado (colaborativo)](#12-levantamento-consolidado-colaborativo)
- [2. Especificação de Requisitos](#2-especificacao-de-requisitos)
  - [2.1 Requisitos Funcionais](#21-requisitos-funcionais)
  - [2.2 Casos de Uso](#22-casos-de-uso)
  - [2.3 Especificação Suplementar](#23-especificacao-suplementar)
    - [Segurança](#seguranca)
    - [Usabilidade](#usabilidade)
    - [Confiabilidade](#confiabilidade)
    - [Desempenho](#desempenho)
  - [2.4 Regras de Negócio](#24-regras-de-negocio)

---

# 1. Levantamento de Requisitos

## 1.1 Levantamento inicial (individual)

- O sistema deve permitir registrar ocorrências policiais  
- O sistema deve permitir consultar ocorrências  
- O sistema deve permitir atualizar ocorrências  
- O sistema deve permitir anexar evidências  
- O sistema deve permitir gerenciar usuários  

---

## 1.2 Levantamento consolidado (colaborativo)

Após discussão em grupo, os requisitos foram refinados:

1. O sistema deve permitir registrar ocorrências com dados completos  
2. O sistema deve permitir consulta com filtros  
3. O sistema deve permitir atualização de ocorrências não arquivadas  
4. O sistema deve permitir anexar múltiplos arquivos  
5. O sistema deve permitir controle de acesso por perfil  
6. O sistema deve garantir segurança e rastreabilidade  

---

# 📋 2. Especificação de Requisitos

---

## 2.1 Requisitos Funcionais

| Tipo | Requisito | Prioridade |
|---|---|---|
| RF | O sistema deve permitir que o policial registre uma nova ocorrência, preenchendo tipo, data, local, descrição, envolvidos e evidências (imagens, documentos, vídeos). | Alta |
| RF | O sistema deve permitir que o delegado revise ocorrências registradas. | Alta |
| RF | O sistema deve permitir que o delegado consulte ocorrências utilizando filtros de tipo, data, local, status e número de protocolo. | Alta |
| RF | O sistema deve permitir que o policial atualize os dados de uma ocorrência existente, desde que ela não esteja arquivada. | Alta |
| RF | O sistema deve permitir que o administrador gerencie os perfis de acesso e permissões de cada usuário. | Alta |
| RF | O sistema deve permitir que o delegado arquive ocorrências já resolvidas. | Média |
| RF | O sistema deve permitir anexar múltiplos arquivos em uma mesma ocorrência. | Média |

---

## 2.2 Casos de Uso

### Caso de Uso: Registrar Ocorrência

**Ator:** Policial  

**Fluxo principal:**
1. O policial acessa o sistema  
2. Seleciona “Nova ocorrência”  
3. Preenche os dados obrigatórios  
4. Anexa evidências  
5. Confirma o registro  
6. O sistema gera um número de protocolo  

---

### Caso de Uso: Consultar Ocorrência

**Ator:** Policial / Delegado  

**Fluxo principal:**
1. O usuário acessa o sistema  
2. Seleciona “Consultar ocorrências”  
3. Aplica filtros de busca  
4. O sistema exibe os resultados  

---

### Caso de Uso: Arquivar Ocorrência

**Ator:** Delegado  

**Fluxo principal:**
1. O delegado acessa a ocorrência  
2. Verifica que está resolvida  
3. Seleciona “Arquivar”  
4. O sistema altera o status  

---

## 2.3 Especificação Suplementar

### Segurança

| Tipo | Requisito | Prioridade |
|---|---|---|
| RNF | O sistema deve exigir autenticação do usuário com nome e senha. | Alta |
| RNF | O sistema deve exigir autenticação com duplo fator de verificação. | Alta |
| RNF | O sistema deve bloquear a conta por 30 minutos após 5 tentativas de login malsucedidas. | Alta |
| RNF | O sistema deve registrar todas as ações realizadas (data, hora, usuário e IP). | Alta |
| RNF | O sistema deve armazenar dados utilizando criptografia. | Alta |
| RNF | O sistema deve registrar tentativas de acesso suspeitas. | Média |

---

### Usabilidade

| Tipo | Requisito | Prioridade |
|---|---|---|
| RNF | O sistema deve seguir diretrizes de acessibilidade. | Alta |
| RNF | O sistema deve permitir que novos usuários registrem uma ocorrência em até 10 minutos. | Média |
| RNF | O sistema deve exibir mensagens de erro claras. | Média |
| RNF | O sistema deve funcionar em diferentes resoluções de tela. | Média |

---

### Confiabilidade

| Tipo | Requisito | Prioridade |
|---|---|---|
| RNF | O sistema deve estar disponível 24/7 com uptime de 99,5%. | Alta |
| RNF | O sistema deve realizar backup automático a cada 4 horas. | Alta |
| RNF | O sistema deve retornar à operação em até 1 hora após falha. | Alta |
| RNF | O sistema deve salvar dados como rascunho em caso de falha. | Média |

---

### Desempenho

| Tipo | Requisito | Prioridade |
|---|---|---|
| RNF | O sistema deve concluir o registro em até 5 segundos. | Alta |
| RNF | O sistema deve suportar múltiplos usuários simultâneos. | Alta |
| RNF | O sistema deve retornar consultas em até 3 segundos. | Média |
| RNF | O sistema deve exibir progresso no upload de evidências. | Média |

---

## 2.4 Regras de Negócio

| ID | Regra |
|---|---|
| RN01 | Toda ocorrência recebe um número de protocolo único e sequencial. |
| RN02 | O registro exige tipo, data, local, descrição e policial responsável. |
| RN03 | Ocorrências resolvidas não podem ser editadas diretamente. |
| RN04 | Ocorrências não podem ser excluídas, apenas arquivadas. |
| RN05 | Cada ocorrência possui um policial responsável. |
| RN06 | Apenas o delegado pode arquivar ocorrências. |
| RN07 | Toda ocorrência deve possuir status (Pendente, Em análise, Resolvida). |