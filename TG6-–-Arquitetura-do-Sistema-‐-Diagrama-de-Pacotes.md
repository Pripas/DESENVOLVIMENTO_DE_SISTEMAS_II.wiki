## Integrantes

- Felipe Prioste Iraola - 10418916
- Gabriel Machado Palacios Muñoz - 10737221
- Giovane Zerbinato de Jesus - 10417013
- Lara Siqueira Goes Arthuso - 10444811
- Sabrina Miyazaki - 10723723

# TG6 – Arquitetura do Sistema: Diagrama de Pacotes

---

## Sumário

- [1. Objetivo](#1-objetivo)
- [2. Arquitetura Escolhida](#2-arquitetura-escolhida)
- [3. Diagrama de Pacotes](#3-diagrama-de-pacotes)
- [4. Descrição das Camadas e Pacotes](#4-descrição-das-camadas-e-pacotes)
  - [4.1 Camada de Apresentação](#41-camada-de-apresentação)
  - [4.2 Camada de Aplicação](#42-camada-de-aplicação)
  - [4.3 Camada de Domínio](#43-camada-de-domínio)
  - [4.4 Camada de Infraestrutura](#44-camada-de-infraestrutura)
- [5. Justificativa da Arquitetura](#5-justificativa-da-arquitetura)

---

## 1. Objetivo

Neste artefato, representamos a arquitetura do Sistema de Registro de Ocorrências Policiais por meio de um **Diagrama de Pacotes UML**. O objetivo é organizar os módulos do sistema em camadas bem definidas, tornando explícitas as responsabilidades de cada parte e as dependências entre elas, garantindo baixo acoplamento, alta coesão e facilidade de manutenção.

---

## 2. Arquitetura Escolhida

A arquitetura adotada é a **Arquitetura em Camadas**, composta por quatro camadas principais:

| Camada | Responsabilidade |
| --- | --- |
| **Apresentação** | Interface com o usuário, incluindo telas, formulários e dashboard |
| **Aplicação** | Orquestração dos casos de uso e coordenação das operações do sistema |
| **Domínio** | Entidades, regras de negócio e modelos centrais do sistema |
| **Infraestrutura** | Persistência, acesso a dados, segurança e serviços técnicos de suporte |

**Justificativa da escolha:** 
A arquitetura em camadas foi escolhida por separar claramente as responsabilidades do sistema, facilitando a organização, manutenção e evolução do projeto. Essa escolha também está alinhada aos componentes identificados anteriormente, como InterfaceSistema, Autenticador, GerenciadorOcorrencias, GeradorRelatorios, GerenciadorUsuarios e BancoDeDados.

Além disso, essa arquitetura contribui para o baixo acoplamento e a alta coesão, pois cada camada possui uma responsabilidade bem definida e se comunica com as demais de forma organizada.



---

## 3. Diagrama de Pacotes

<img width="667" height="790" alt="image" src="https://github.com/user-attachments/assets/efad8c43-610e-488c-bc18-51694bb1d35a" />

O diagrama representa a arquitetura lógica do sistema por meio de pacotes organizados em quatro camadas: Apresentação, Aplicação, Domínio e Infraestrutura.

As dependências principais fluem da camada de Apresentação para a camada de Aplicação. A camada de Aplicação coordena os casos de uso e utiliza os elementos do Domínio e os serviços técnicos da Infraestrutura. Dessa forma, evita-se dependência inversa desnecessária e mantém-se a separação de responsabilidades entre as partes do sistema.

---

## 4. Descrição das Camadas e Pacotes

### 4.1 Camada de Apresentação

É a camada mais externa do sistema. Contém todos os elementos responsáveis pela interação direta com os usuários: Policiais, Delegados e Administradores.

| Pacote | Descrição |
| --- | --- |
| **UI.Autenticacao** | Telas de login e controle de acesso ao sistema |
| **UI.Ocorrencias** | Telas de registro, consulta, atualização e detalhes de ocorrências |
| **UI.Relatorios** | Dashboard e visualização de relatórios gerenciais |

> **Corresponde ao componente do TG5:** `InterfaceSistema`

---

### 4.2 Camada de Aplicação

Responsável por orquestrar os casos de uso do sistema. Coordena as entidades do domínio para executar as operações solicitadas pela camada de apresentação, sem concentrar regras de negócio diretamente.

| Pacote | Descrição |
| --- | --- |
| **Servico.Auth** | Lógica de autenticação, validação de credenciais e controle de permissões por perfil |
| **Servico.Ocorrencia** | Casos de uso relacionados ao registro, consulta, atualização, revisão e arquivamento de ocorrências |
| **Servico.Relatorio** | Geração e exportação de relatórios gerenciais com base nas ocorrências registradas |

> **Corresponde aos componentes do TG5:** `Autenticador`, `GerenciadorOcorrencias`, `GeradorRelatorios`, `GerenciadorUsuarios`

---

### 4.3 Camada de Domínio

É o núcleo do sistema. Contém as entidades e regras de negócio essenciais, sem dependência de nenhuma tecnologia ou framework externo.

| Pacote | Descrição |
| --- | --- |
| **Modelo.Ocorrencia** | Entidade Ocorrência com seus atributos (data, local, tipo, status, descrição) e regras de negócio associadas |
| **Modelo.Usuario** | Entidades de usuário por perfil: Policial, Delegado e Administrador, com seus respectivos atributos e papéis |
| **Modelo.Evidencia** | Entidades relacionadas a evidências, imagens e arquivos anexos às ocorrências |

> **Corresponde às entidades do Modelo de Domínio (TG2):** Ocorrência, Usuário, Tipo de Ocorrência, Status, Local, Testemunha, Evidência, Imagem

---

### 4.4 Camada de Infraestrutura

Camada mais interna. Responsável por prover os serviços técnicos que suportam o funcionamento do sistema, como persistência de dados e segurança.

| Pacote | Descrição |
| --- | --- |
| **Persistencia.BD** | Configuração e acesso ao banco de dados relacional onde ficam armazenadas as ocorrências, usuários e evidências |
| **Repositorio** | Implementação dos repositórios de acesso a dados (operações CRUD para cada entidade do domínio) |
| **Seguranca** | Mecanismos de criptografia de senhas, geração e validação de tokens (JWT) e controle de sessão |

> **Corresponde ao componente do TG5:** `BancoDeDados`

---

## 5. Justificativa da Arquitetura

A escolha pela **Arquitetura em Camadas** está diretamente alinhada com os requisitos não funcionais levantados no TG3 e os critérios de qualidade definidos no TG1:

| Critério | Como a arquitetura atende |
| --- | --- |
| **Segurança** | A camada de Infraestrutura isola os mecanismos de criptografia e JWT; a camada de Aplicação controla o acesso por perfil antes de qualquer operação |
| **Confiabilidade** | A separação entre Domínio e Infraestrutura evita que falhas de persistência contaminem as regras de negócio |
| **Usabilidade** | A camada de Apresentação pode evoluir de forma independente, permitindo melhorias na interface sem alterar a lógica de negócio |
| **Disponibilidade** | A arquitetura em camadas permite escalar horizontalmente a camada de Aplicação sem impactar as demais |
| **Desempenho** | Repositórios na camada de Infraestrutura podem ser otimizados com cache e índices sem alterar os serviços de Aplicação |

Além disso, essa arquitetura está em consonância com a **modularização apresentada no TG5**, onde cada componente identificado no Diagrama de Componentes é agora mapeado para um ou mais pacotes dentro das camadas correspondentes.