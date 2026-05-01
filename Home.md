# TG4 - Modelos de Interação com Aplicação de Padrões GRASP

## Integrantes
* Felipe Prioste Iraola - 10418916
* Gabriel Machado Palacios Muñoz - 10737221
* Giovane Zerbinato de Jesus - 10417013
* Lara Siqueira Goes Arthuso - 10444811
* Sabrina Miyazaki - 10723723

---

## 1. Diagrama de Sequência de Projeto
Considerando o caso de uso principal: **Registrar Ocorrência**.

```mermaid
sequenceDiagram
    autonumber
    actor P as Policial
    participant T as TelaRegistro
    participant C as OcorrenciaController
    participant O as Ocorrencia
    participant AP as ArmazenamentoPersistente

    Note over C: GRASP: Controlador
    P->>T: confirmarRegistro(dados)
    T->>C: registrarOcorrencia(dados)
    activate C
    
    C->>O: validarDados(dados)
    activate O
    Note right of O: GRASP: Especialista
    O-->>C: dadosValidos
    deactivate O
    
    C->>O: gerarProtocolo()
    
    C->>AP: salvar(Ocorrencia)
    activate AP
    Note right of AP: GRASP: Fabricação Pura
    AP-->>C: sucesso
    deactivate AP

    C-->>T: exibirConfirmacao()
    T-->>P: Registro realizado com sucesso!
    deactivate C