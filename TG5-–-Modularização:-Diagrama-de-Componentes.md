# TG5 – Modularização: Diagrama de Componentes

## Integrantes

- Felipe Prioste Iraola - 10418916
- Gabriel Machado Palacios Muñoz - 10737221
- Giovane Zerbinato de Jesus - 10417013
- Lara Siqueira Goes Arthuso - 10444811
- Sabrina Miyazaki - 10723723

---

## Sumário

- [1. Objetivo](#1-objetivo)
- [2. Diagrama de Componentes](#2-diagrama-de-componentes)
- [3. Descrição dos Componentes](#3-descrição-dos-componentes)
- [4. Descrição das Conexões](#4-descrição-das-conexões)
- [5. Considerações Finais](#5-considerações-finais)

---

## 1. Objetivo

Neste artefato, buscamos representar a arquitetura geral do sistema de gerenciamento de ocorrências policiais por meio de um diagrama de componentes. A proposta foi organizar o sistema em módulos principais, facilitando a visualização das responsabilidades de cada parte e das dependências existentes entre elas.

Para isso, utilizamos uma visão de alto nível, conhecida como visão caixa-preta, conforme apresentado em aula. Essa abordagem permite compreender como os componentes se relacionam sem a necessidade de detalhar suas implementações internas.

A divisão dos componentes foi pensada com o objetivo de manter o sistema mais organizado, com responsabilidades bem definidas, baixo acoplamento e maior facilidade de manutenção.

---

## 2. Diagrama de Componentes

```mermaid
flowchart TD

    Interface["<<component>><br>InterfaceSistema"]

    Auth["<<component>><br>Autenticador"]

    Ocorrencias["<<component>><br>GerenciadorOcorrencias"]

    Relatorios["<<component>><br>GeradorRelatorios"]

    Usuarios["<<component>><br>GerenciadorUsuarios"]

    BD["<<component>><br>BancoDeDados"]

    Interface --> Auth

    Auth --> Ocorrencias

    Ocorrencias --> BD

    Relatorios --> BD

    Usuarios --> BD
```

---

## 3. Descrição dos Componentes

### InterfaceSistema

Representa a camada de interação entre os usuários e o sistema. É por meio dela que policiais, delegados e administradores acessam as funcionalidades disponíveis, como registrar ocorrências, consultar informações e gerenciar dados do sistema.

### Autenticador

É responsável pelo processo de autenticação dos usuários. Esse componente valida o login e verifica se o usuário possui permissão para acessar determinadas funcionalidades, contribuindo para a segurança do sistema.

### GerenciadorOcorrencias

É o principal componente do sistema, pois concentra as funcionalidades relacionadas às ocorrências policiais. Ele permite registrar, consultar, atualizar, revisar e arquivar ocorrências, de acordo com as permissões de cada usuário.

### GeradorRelatorios

Responsável por gerar relatórios e consultas gerenciais a partir das informações armazenadas no sistema. Esse componente atende principalmente às necessidades dos delegados, que podem acompanhar e analisar os registros de ocorrências.

### GerenciadorUsuarios

Responsável pelo controle dos usuários do sistema, incluindo cadastro, perfis de acesso e permissões. Esse componente é importante para garantir que cada usuário tenha acesso apenas às funcionalidades compatíveis com seu papel.

### BancoDeDados

Representa o local onde as informações do sistema são armazenadas de forma persistente. Nele ficam registrados dados como ocorrências, usuários, evidências, permissões e demais informações necessárias para o funcionamento do sistema.

---

## 4. Descrição das Conexões

A **InterfaceSistema** está conectada ao **Autenticador**, pois antes de acessar as funcionalidades do sistema, o usuário precisa realizar login e ter sua identidade validada.

O **Autenticador** está conectado ao **GerenciadorOcorrencias**, pois somente usuários autenticados e autorizados podem acessar funcionalidades relacionadas ao registro, consulta e atualização de ocorrências.

O **GerenciadorOcorrencias** está conectado ao **BancoDeDados**, pois as informações das ocorrências precisam ser armazenadas, consultadas e atualizadas de forma segura e persistente.

O **GeradorRelatorios** está conectado ao **BancoDeDados**, pois os relatórios são produzidos com base nas informações já registradas no sistema, como ocorrências, status, datas e responsáveis.

O **GerenciadorUsuarios** está conectado ao **BancoDeDados**, pois os dados dos usuários, seus perfis e suas permissões precisam ser armazenados e consultados sempre que necessário.

---

## 5. Considerações Finais

A construção do diagrama de componentes ajudou a visualizar melhor a organização geral do sistema e a relação entre seus principais módulos. Com essa representação, fica mais fácil compreender como cada parte contribui para o funcionamento da aplicação.

A escolha pela visão caixa-preta foi adequada para este momento do projeto, pois o objetivo era representar a arquitetura em nível mais alto, sem entrar em detalhes de implementação. Dessa forma, o diagrama contribui para uma melhor compreensão da estrutura do sistema e para futuras etapas de desenvolvimento.