# TG4 - Modelos de Interação com Aplicação de Padrões GRASP

## Integrantes
* Felipe Prioste Iraola - 10418916
* Gabriel Machado Palacios Muñoz - 10737221
* Giovane Zerbinato de Jesus - 10417013
* Lara Siqueira Goes Arthuso - 10444811
* Sabrina Miyasaki - 10723723

---

## 1. Diagrama de Sequência de Projeto
Considerando o caso de uso principal: **Registrar Ocorrência**.

```mermaid
sequenceDiagram
    autonumber
    actor P as :Policial
    participant T as :TelaRegistro
    participant C as :OcorrenciaController
    participant O as :Ocorrencia
    participant AP as :ArmazenamentoPersistente

    P->>T: confirmarRegistro(dados)
    activate T
    T->>C: registrarOcorrencia(dados)
    activate C
    
    %% Padrão Especialista: A Ocorrência valida a si mesma
    C->>O: validarDados(dados)
    activate O
    O-->>C: dadosValidos
    deactivate O
    
    %% Regra de Negócio RN01
    C->>O: gerarProtocolo()
    
    %% Padrão Fabricação: Classe criada para não sobrecarregar a Ocorrência
    C->>AP: salvar(Ocorrencia)
    activate AP
    AP-->>C: sucesso
    deactivate AP

    C-->>T: exibirConfirmacao()
    T-->>P: "Registro realizado com sucesso!"
    deactivate C
    deactivate T

```


## 2. Aplicação dos Padrões GRASP
A modelagem do diagrama de interação buscou a atribuição de responsabilidades de forma metódica, utilizando os princípios GRASP para garantir a qualidade do projeto de software:

Controlador (Controller): Foi utilizada a classe OcorrenciaController como o objeto responsável por receber e coordenar os eventos do sistema vindos da TelaRegistro. O uso deste padrão evita que a camada de interface possua lógica de negócio, promovendo a Alta Coesão.

Especialista na Informação (Information Expert): As responsabilidades de validarDados() e gerarProtocolo() foram atribuídas à classe Ocorrencia. Por ser a detentora dos atributos (data, local, descrição), a classe é a especialista natural para realizar tais operações, o que apoia o Baixo Acoplamento.

Fabricação Pura (Pure Fabrication): Seguindo os conceitos apresentados em aula, foi criada a classe ArmazenamentoPersistente. A atribuição da responsabilidade de gravação de dados a uma classe de domínio como a Ocorrencia prejudicaria sua coesão. Assim, essa "invenção" técnica permite manter a lógica de domínio separada da persistência.

Indireção: O objeto ArmazenamentoPersistente atua como um mediador entre o controlador e o banco de dados. Esta indireção evita o acoplamento direto entre os componentes, facilitando o reuso e a manutenção do sistema.