# TG5 – Modularização: Diagrama de Componentes

## Integrantes

- Felipe Prioste Iraola - 10418916
- Gabriel Machado Palacios Muñoz - 10737221
- Giovane Zerbinato de Jesus - 10417013
- Lara Siqueira Goes Arthuso - 10444811
- Sabrina Miyazaki - 10723723

---

## Sumário
1. Objetivo
2. Diagrama de Componentes
3. Descrição dos Componentes
4. Descrição das Conexões
5. Considerações Finais

---

## 1. Objetivo

O diagrama de componentes foi elaborado para representar uma visão de alto nível da arquitetura do sistema de gerenciamento de ocorrências policiais. Foi utilizada a visão caixa-preta, conforme apresentado em aula, pois esse tipo de modelagem permite representar os principais módulos do sistema e suas dependências sem detalhar a implementação interna. Os componentes foram organizados de forma modular, buscando baixo acoplamento, alta coesão e melhor organização da arquitetura do sistema.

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
Responsável pela interação entre os usuários e o sistema. Permite acesso às funcionalidades de registro, consulta e gerenciamento de ocorrências.

### Autenticador
Responsável pela autenticação dos usuários através de login e validação de permissões de acesso.

### GerenciadorOcorrencias
Responsável pelo gerenciamento das ocorrências policiais, incluindo registro, consulta, atualização, revisão e arquivamento.

### GeradorRelatorios
Responsável pela geração de relatórios e consultas gerenciais realizadas pelos delegados.

### GerenciadorUsuarios
Responsável pelo gerenciamento de usuários, perfis e permissões do sistema.

### BancoDeDados
Responsável pelo armazenamento persistente das informações do sistema, incluindo ocorrências, usuários, evidências e permissões.

---

## 4. Descrição das Conexões

O componente InterfaceSistema está conectado ao componente Autenticador, pois todos os usuários precisam realizar autenticação antes de acessar o sistema.

O componente Autenticador está conectado ao componente GerenciadorOcorrencias, garantindo que apenas usuários autorizados possam acessar funcionalidades relacionadas às ocorrências.

O componente GerenciadorOcorrencias está conectado ao BancoDeDados, pois necessita armazenar e consultar informações relacionadas às ocorrências policiais.

O componente GeradorRelatorios está conectado ao BancoDeDados, pois utiliza os dados armazenados para gerar relatórios e consultas gerenciais.

O componente GerenciadorUsuarios está conectado ao BancoDeDados para armazenar informações relacionadas aos usuários, permissões e níveis de acesso.

---

## 5. Considerações Finais

A utilização do diagrama de componentes permitiu representar de forma clara a arquitetura do sistema e a comunicação entre seus principais módulos.

A modelagem em visão caixa-preta facilitou a representação dos componentes de alto nível do sistema, destacando suas responsabilidades e dependências principais, conforme os conceitos apresentados na disciplina.