2. Aplicação dos Padrões GRASP
A modelagem do diagrama de interação buscou a atribuição de responsabilidades de forma metódica, utilizando os princípios GRASP para garantir a qualidade do projeto de software:

Controlador (Controller): Foi utilizada a classe OcorrenciaController como o objeto responsável por receber e coordenar os eventos do sistema vindos da TelaRegistro. O uso deste padrão evita que a camada de interface possua lógica de negócio, promovendo a Alta Coesão da interface de usuário.

Especialista na Informação (Information Expert): As responsabilidades de validarDados() e gerarProtocolo() foram atribuídas à classe Ocorrencia. Por ser a detentora dos atributos (data, local, descrição), a classe é a especialista natural para realizar tais operações, o que apoia o Baixo Acoplamento.

Fabricação Pura (Pure Fabrication): Seguindo os conceitos apresentados em aula, foi criada a classe ArmazenamentoPersistente. A atribuição da responsabilidade de gravação de dados a uma classe de domínio como a Ocorrencia prejudicaria sua coesão. Assim, essa "invenção" técnica permite manter a lógica de domínio separada da persistência.

Indireção: O objeto ArmazenamentoPersistente atua como um mediador entre o controlador e o banco de dados. Essa indireção evita o acoplamento direto entre os componentes, facilitando o reuso e a manutenção do sistema caso haja mudanças na tecnologia de armazenamento.