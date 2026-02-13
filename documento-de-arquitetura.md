

# 1. Visão Geral

O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo. Trazendo desde a genelarização de classe a suas respectiveis subclasses 


<img width="1080" height="540" alt="Diagrama sem nome-Página-1 drawio (1)" src="https://github.com/user-attachments/assets/902c517e-67cb-4e15-b6c8-a5b5d87583bd" />


# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Pessoa|Superclasse abstrata que representa qualquer pessoa que interage com o sistema.|Nome, email, telefone,cpf|
|Aluno|Subclasse de Pessoa. Representa o estudante que cometeu a infração.|matricula, turma|
|Responsável| Subclasse que reprenseta o Responsável do aluno,caso ele seja menor de idade. posuíndo uma relação bidimensinal com a classe, já que conpartilha uma relação de depêndecia com o aluno. |   matrícula do aluno, turma do filho e  paretesco|
|Professor| Subclasse de Pessoa, o responsável por relata a infração.| matricula e turma relacionada  |
|Coodernador| Subclasse de Pessoa que representa que é uma das chaves cruciais para o andar da infração| matricula funcionário e o setor responsável.|
|Direção | Subclasse de Pessoa que Opera como regente para a determinar a pernalidade do aluno.| maricula da gestora |
|Infração | Classe responsável por armazena o relato do professor sobre a ocorrência do aluno.| tipo de infraçao,data da infração, relato do professor e sattus sobre a averiguação do caso. |

# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Pessoa|nome|String(100)|Nome completo da pessoa.|Obrigatório|
||email|String(100)|Email para login e notificações.|Obrigatório,Único|
||||||
|Aluno|matricula|String(50)|Matrícula única do aluno.|Chave primária|
||||||