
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
    autonumber
    actor P as Policial
    participant T as TelaRegistroOcorrencia
    participant C as OcorrenciaController
    participant O as Ocorrencia
    participant E as Evidencia
    participant AP as ArmazenamentoPersistente

    P->>T: confirmarRegistro(dados, arquivos)
    T->>C: registrarOcorrencia(dados, arquivos)

    C->>O: criarOcorrencia(dados)
    O->>O: validar()

    alt dados invalidos
        O-->>C: erroValidacao
        C-->>T: exibirErroCamposObrigatorios()
        T-->>P: Preencha todos os campos obrigatorios
    else dados validos
        O-->>C: dadosValidos

        O->>O: definirStatus(Pendente)

        loop para cada arquivo
            C->>E: criarEvidencia(arquivo)
            C->>O: adicionarEvidencia
        end

        C->>AP: salvar(O)
        AP-->>C: sucesso e numeroProtocolo

        C-->>T: exibirConfirmacao(numeroProtocolo)
        T-->>P: Registro realizado com sucesso
    end
```


## 2. Aplicação dos Padrões GRASP

Controlador: A classe OcorrenciaController foi usada como ponto central para receber as ações da TelaRegistro e organizar o fluxo do sistema. Isso evita que a interface precise lidar com regras de negócio, deixando cada parte com sua responsabilidade e mantendo o sistema mais organizado.

Especialista na Informação: A validação dos dados e a geração do protocolo ficaram com a classe Ocorrencia, já que ela possui essas informações. Dessa forma, faz mais sentido que ela mesma execute essas tarefas, sem depender do controlador para manipular seus dados, o que ajuda a reduzir o acoplamento.

Fabricação Pura: Foi criada a classe ArmazenamentoPersistente para cuidar apenas da parte de salvar os dados. Se isso ficasse dentro da Ocorrencia, a classe acabaria acumulando responsabilidades que não são dela. Separar isso ajuda a manter o código mais limpo e organizado.

Indireção: A classe ArmazenamentoPersistente também funciona como uma ponte entre o controlador e o banco de dados. Isso evita que o sistema fique diretamente dependente do banco, facilitando mudanças futuras e manutenção.