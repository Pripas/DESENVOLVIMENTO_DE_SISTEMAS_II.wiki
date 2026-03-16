# TG1 – Sistema de Registro de Ocorrências Policiais

## Integrantes

- Felipe Prioste Iraola - 10418916
- Gabriel Machado Palacios Muñoz - 10737221
- Giovane Zerbinato de Jesus - 10417013
- Lara Siqueira Goes Arthuso - 10444811
- Sabrina Miyazaki - 10723723

##  Sumário
- [1. Cenário de Negócio / Concepção](#1-cenário-de-negócio--concepção)
- [2. Modelo de Caso de Uso](#2-modelo-de-caso-de-uso)
- [3. Caso de Uso Crítico](#3-caso-de-uso-crítico)
- [4. Diagrama de Caso de Uso UML](#4-diagrama-de-caso-de-uso-uml)

---

## 1. Cenário de Negócio / Concepção

###  Problema/Oportunidade Percebida
Atualmente, em muitas delegacias e unidades policiais, o registro de ocorrências pode ser demorado e o sistema usado pode ser lento e não funcional. Informações importantes podem ficar dispersas ou difíceis de consultar rapidamente.

###  Razão ou Justificativa para esta Demanda
Um sistema digital centralizado permitirá registrar ocorrências de forma mais rápida, padronizada e segura, além de facilitar a consulta de informações por policiais autorizados de diferentes cargos.

###  Descrição Sucinta do Produto de Software
O sistema será uma plataforma digital que permitirá o registro, consulta e gerenciamento de ocorrências policiais. Policiais poderão cadastrar novas ocorrências, atualizar informações, anexar evidências e será possível consultar registros anteriores.

###  Clientes, Usuários e Envolvidos

#### Clientes:
- Órgãos de segurança pública
- Secretarias de segurança

#### Usuários:
- Policiais
- Delegados

#### Envolvidos/Impactados:
- Vítimas
- Testemunhas
- Investigadores
- Sistema judiciário

###  Principais Critérios de Qualidade do Sistema

| Critério | Descrição |
|----------|-----------|
| **Segurança** | Proteção absoluta dos dados das ocorrências |
| **Confiabilidade** | Evitar perda de informações |
| **Usabilidade** | Sistema fácil e intuitivo de usar pelos policiais |
| **Disponibilidade** | Acesso rápido quando necessário - sistema 24/7 |
| **Desempenho** | Consultas e registros rápidos |

---

## 2. Modelo de Caso de Uso

### Atores do Sistema
-  **Policial**
-  **Delegado**
-  **Administrador do sistema**

### Casos de Uso de Negócio por Ator

#### Policial
| Caso de Uso | Descrição |
|-------------|-----------|
| **Registrar ocorrência** | Permite que o policial registre uma nova ocorrência no sistema, inserindo informações como data, local, envolvidos e descrição do ocorrido |
| **Consultar ocorrência** | Permite que o usuário busque ocorrências registradas no sistema |
| **Atualizar ocorrência** | Permite modificar ou adicionar novas informações a uma ocorrência existente |
| **Anexar evidências** | Permite anexar fotos, documentos ou outros arquivos relacionados à ocorrência |

#### Delegado
| Caso de Uso | Descrição |
|-------------|-----------|
| **Revisar ocorrência** | Permite que o delegado revise as ocorrências registradas pelos policiais |
| **Aprovar ocorrência** | Permite aprovar ocorrências após revisão |
| **Consultar relatórios** | Permite visualizar relatórios e estatísticas do sistema |

#### Administrador
| Caso de Uso | Descrição |
|-------------|-----------|
| **Gerenciar usuários** | Permite ao administrador criar, remover ou modificar usuários do sistema |
| **Gerenciar permissões** | Permite controlar níveis de acesso dos usuários |

> **Observação:** Caso uma ocorrência já tenha sido resolvida, o administrador pode removê-la do sistema.

---

## 3. Caso de Uso Crítico

###  Registrar Ocorrência

**Ator principal:** Policial

**Descrição:**
Permite registrar uma nova ocorrência policial no sistema.

#### Fluxo Principal:
1. O policial acessa o sistema
2. Seleciona a opção "Registrar Ocorrência"
3. O sistema apresenta um formulário
4. O policial preenche os dados da ocorrência (data, local, descrição, envolvidos)
5. O policial confirma o registro
6. O sistema salva a ocorrência no banco de dados
7. O sistema exibe a confirmação de registro realizado com sucesso

#### Fluxos Alternativos:

**A1 – Dados incompletos**
- O sistema informa que existem campos obrigatórios não preenchidos
- O policial deve completar os dados antes de registrar


**A2 – Erro no sistema**
- O sistema informa que ocorreu um erro ao registrar a ocorrência
- A operação é cancelada e o usuário é orientado a tentar novamente

---

## 4. Diagrama de Caso de Uso UML
<img width="1056" height="964" alt="Bem-vindo ao FigJam" src="https://github.com/user-attachments/assets/e7bd1631-c84b-44aa-8e95-943262f8e961" />

---

## 5. Modelo de Domínio
<img width="1056" height="967" alt="modelodominio (4)" src="https://github.com/user-attachments/assets/850faf6a-f14a-40c0-8d2d-0ebc18bbe611" />


**Descrição:** O modelo de domínio foi criado analisando o cenário de negócio do sistema e os casos de uso definidos anteriormente. Primeiro foram identificados os principais elementos do problema, observando palavras importantes na descrição do sistema, como ocorrência, policial, delegado, evidência, entre outros. Esses conceitos representam partes do mundo real envolvidas no registro de ocorrências e foram transformados em classes no modelo. Após definir as classes principais do domínio, também foram definidos os atributos de cada uma delas, representando as principais informações desses elementos. Por fim, foram definidos os relacionamentos e as quantidades entre as classes, mostrando como esses elementos se conectam e interagem.