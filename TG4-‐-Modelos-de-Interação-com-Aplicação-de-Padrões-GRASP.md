
## Integrantes
* Felipe Prioste Iraola - 10418916
* Gabriel Machado Palacios Muñoz - 10737221
* Giovane Zerbinato de Jesus - 10417013
* Lara Siqueira Goes Arthuso - 10444811
* Sabrina Miyasaki - 10723723

---

## 1. Diagrama de Sequência de Projeto – Caso de Uso: Registrar Ocorrência

```mermaid
sequenceDiagram
    actor P as Policial
    participant T as TelaRegistro
    participant C as OcorrenciaController
    participant O as Ocorrencia
    participant AP as ArmazenamentoPersistente

    P->>T: confirmarRegistro(dados)
    T->>C: registrarOcorrencia(dados)

    C->>O: criarOcorrencia(dados)
    O->>O: validar()

    alt dados invalidos
        C-->>T: exibirErro()
        T-->>P: Dados obrigatorios faltando
    else dados validos
        O->>O: gerarProtocolo()
        C->>AP: salvar(O)
        C-->>T: confirmacao
        T-->>P: Registro realizado com sucesso
    end
```


## 2. Aplicação dos Padrões GRASP
Controlador:
A classe OcorrenciaController foi usada para receber as ações da TelaRegistro e organizar o fluxo do sistema no caso de uso de registrar ocorrência. Assim, a interface não precisa lidar com regras de negócio, apenas repassa as informações, enquanto o controlador coordena as operações entre os objetos.

Especialista na Informação:
A classe Ocorrencia ficou responsável por validar os dados e gerar (ou receber) o número de protocolo, pois possui as informações necessárias para isso. Dessa forma, faz mais sentido que ela mesma execute essas tarefas, mantendo a responsabilidade próxima dos dados.

Fabricação Pura:
A classe ArmazenamentoPersistente foi criada para cuidar exclusivamente da persistência dos dados. Isso evita que a classe Ocorrencia tenha responsabilidades que não fazem parte do seu papel principal, deixando o sistema mais organizado.

Indireção:
A classe ArmazenamentoPersistente também atua como intermediária entre o controlador e o banco de dados. Isso reduz a dependência direta entre as classes de negócio e a forma de armazenamento, facilitando futuras alterações no sistema.

Observação:
A solução também favorece alta coesão e baixo acoplamento, já que cada classe possui responsabilidades bem definidas e dependências reduzidas. O uso dos padrões GRASP ajudou a organizar melhor o sistema, facilitando sua manutenção e evolução.