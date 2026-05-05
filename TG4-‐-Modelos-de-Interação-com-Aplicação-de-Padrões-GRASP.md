
## Integrantes
* Felipe Prioste Iraola - 10418916
* Gabriel Machado Palacios Muñoz - 10737221
* Giovane Zerbinato de Jesus - 10417013
* Lara Siqueira Goes Arthuso - 10444811
* Sabrina Miyasaki - 10723723

---

## 1. Diagrama de Sequência de Projeto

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
A classe OcorrenciaController foi usada para receber as ações da TelaRegistro e organizar o fluxo do sistema no caso de uso de registrar ocorrência. Assim, a interface não precisa lidar com regras de negócio, só repassa as informações, e o controlador coordena o que precisa ser feito.

Especialista na Informação:
A classe Ocorrencia ficou responsável por validar os dados e gerar o número de protocolo, já que ela tem todas as informações necessárias para isso. Faz mais sentido que ela mesma cuide dessas tarefas do que deixar isso no controlador.

Fabricação Pura:
A classe ArmazenamentoPersistente foi criada para cuidar da parte de salvar os dados. Se essa responsabilidade ficasse dentro da Ocorrencia, a classe ficaria com funções que não são exatamente do seu papel. Separar isso ajuda a manter o sistema mais organizado.

Indireção:
A classe ArmazenamentoPersistente também funciona como um intermediário entre o controlador e o banco de dados. Isso evita que o restante do sistema fique muito dependente de como os dados são armazenados, o que facilita mudanças no futuro.