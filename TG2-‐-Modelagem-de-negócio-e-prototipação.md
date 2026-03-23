## Integrantes

- Felipe Prioste Iraola - 10418916
- Gabriel Machado Palacios Muñoz - 10737221
- Giovane Zerbinato de Jesus - 10417013
- Lara Siqueira Goes Arthuso - 10444811
- Sabrina Miyazaki - 10723723

##  Sumário
- [1. Modelo de Domínio](#2-modelo-de-domínio)
- [2. Prototipação](#2-prototipação)

## 1. Modelo de Domínio

<p align="center">
<img width="1536" height="1024" alt="ModeloUML_TG2" src="https://github.com/user-attachments/assets/4bfac45b-27e6-43f2-86a9-772c814e5a40" />
</p>
**Descrição:** A modelagem de domínio foi construída com base nas telas do sistema desenvolvidas no protótipo, principalmente nas funcionalidades de registrar ocorrência, consultar ocorrência e visualizar detalhes da ocorrência. A entidade central definida foi Ocorrência, por representar o principal elemento do sistema. A partir dela, foram identificadas outras entidades relacionadas, como Usuário, Tipo de Ocorrência, Status da Ocorrência, Local da Ocorrência, Imagem da Ocorrência, Testemunha e Evidência.

Os atributos e relacionamentos foram definidos com base nas informações exibidas e preenchidas nas telas, garantindo que o modelo representasse de forma fiel o funcionamento do sistema. Assim, a modelagem foi elaborada a partir dos casos de uso e dos elementos presentes na interface, organizando os conceitos do domínio de maneira clara e objetiva.

## 2. Prototipação


## Tela de login
A tela de login permite que usuários autorizados acessem o **Sistema Policial de Registro de Ocorrências**. Nela, o usuário deve inserir suas credenciais para entrar no sistema.

<p align="center">
<img width="488" height="519" alt="image" src="https://github.com/user-attachments/assets/b32f6aca-3475-49e6-a47c-a6832c2d75ef" />

</p>

### Tela Principal / Dashboard

A tela principal (Dashboard) é exibida após o login no sistema e apresenta uma visão geral das ocorrências registradas. Ela permite que o usuário visualize rapidamente informações importantes e acesse as principais funcionalidades do sistema.

<p align="center">
<img width="824" height="518" alt="image" src="https://github.com/user-attachments/assets/d7b37902-b4d6-4774-ac78-d94dc25f7e36" />

</p>

### Registro de Ocorrências

A tela de registro de ocorrência permite ao usuário inserir e cadastrar novas ocorrências no sistema. Nela, é possível informar o tipo de ocorrência, data, local e descrição dos fatos, além de anexar imagens para complementar as informações.

<p align="center">
<img width="952" height="602" alt="Captura de tela 2026-03-22 113531" src="https://github.com/user-attachments/assets/9f4fbb36-231a-4a59-8838-838dd15ab0fe" />
</p>

### Consulta de Ocorrências

A tela de consulta de ocorrência permite ao usuário visualizar as ocorrências registradas no sistema de forma organizada. Nela, é possível utilizar filtros e realizar buscas para encontrar ocorrências específicas, além de acompanhar informações como tipo, data, local e status de cada registro.

<p align="center">
<img width="956" height="601" alt="image" src="https://github.com/user-attachments/assets/518cae0b-0fc7-4a1b-a007-58d82b96dba3" />
</p>


### Detalhes da Ocorrência

A tela de detalhes da ocorrência permite ao usuário visualizar informações completas de um registro específico. Nela, é possível consultar dados como tipo de ocorrência, data, local, status, descrição dos fatos, testemunhas e evidências relacionadas. Além disso, a interface oferece a opção de atualizar o status da ocorrência, facilitando o acompanhamento e a gestão do caso.

<p align="center">
<img width="953" height="600" alt="image" src="https://github.com/user-attachments/assets/3730c026-7c97-46b3-b46d-0fa0ef86625c" />
</p>

