

# 1. Visão Geral

O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo. Trazendo, uma Superclasse que servirá como classe responsável por organizar as Subclasses solicitadas. 
<img width="2000" height="1000" alt="image" src="https://github.com/user-attachments/assets/c052f2a9-b0fc-4348-9651-c2886e8f2dd4" />


 # conforme solicitado o diagrama apresenta os seguintes do compornetentes do UML:


 - Uma superclasse que represente a pessoa física, éromitindo maior vizualidade e entendimento do que está acontecendo ao úsuarío.
 - Classe abstratas que respresente objetos físicos ou não do mundo real, para facilidade de entedimento a sua futura ultilização.
 - Representaçõo de setas corretas que conectam cada classe com sua classe correspodente.
 - Generalização ao máximo para o que o fluxo faça sentido e possa ser adaptavél futuramente.

# Guiar de como visual das Setas UML:
  - As que reprezentam açãoes, do Funcionario físico dentro do sistema são representadas atráves de setas amarelas.
  - A represntação de setas biderecinais são usadas e usada a cor azul.
  - para represnta herança ultilizei um caminho na direita e subsetas que se ligam a ele.


O diagrama faz parte da arquitetação sobre a melhoria do modo em que as infrações são relaizadas no sistema atual do IFPI, com o objetivo de melhorara o atual sistemaa o mordenizado, sendo integrado um processo mais equilibarado e completo do que o atual, prezando pela qualidade de atendimento e  aramenamento de dados, para assim, quem cometeu ainfração seja pernalizado o quanto antes. melhorando o ciclo de vida atual.




# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe,  com suas respectivas responsabilidades, atributos e médotos principais.

|Classe|Descrição|Atributos Principais|Medótos da classe|
|------|---------|--------------------|------|
|Pessoa|Superclasse abstrata que representa qualquer pessoa que interage com o sistema.|Nome, email, telefone,cpf| Login(CPF, email): Boolean|
|Aluno|Subclasse de Pessoa. Representa o estudante que cometeu a infração.|matricula, turma|Visualiza_infraco(): void|
|Responsável| Subclasse que reprenseta o Responsável do aluno,caso ele seja menor de idade. posuíndo uma relação bidimensinal com a classe, já que conpartilha uma relação de depêndecia com o aluno. |   matrícula do aluno, turma do filho e  paretesco|Visualiza_infraco(): void e assinar_documento(string):string|
|Professor| Subclasse de Pessoa, o responsável por relata a infração.| matricula e turma relacionada  |Registrar_infracao(): boolean, editar_infracao boolean e ver_infrcao void.|
|Coodernador| Subclasse de Pessoa que representa que é uma das chaves cruciais para o andar da infração| matricula funcionário e o setor responsável.| averiguar_infracao():boolean, enacminha_perdido_a_direcao():boolean visualizar_infracao():void|
|Direção | Subclasse de Pessoa que Opera como regente para a determinar a pernalidade do aluno.| maricula da gestora |averiguar_infracao():boolean, emitir_pernalidade():int visualizar_infracao():void|
|Infração | Classe responsável por armazenar o relato do professor sobre a ocorrência do aluno.| tipo de infraçao,data da infração, relato do professor e sattus sobre a averiguação do caso. | gerar_notificao():boolean, emitir_perdido_Asuperirores(): boolean e atualizar_status.|
|Registro_infração| Subclasse que tem como obejtivo, guarda o registro da infração craida pelo professor para que os devidos respionsaveis averiguir o caso.| a classe não possui atributos, sevindo como um struct dentro do sistema.|dados_infraco():void e atualizar_staus(): boolean|
|Notificação | classe resposável por guarda as informações da notificação gerada ao resposavel pelo sistema quando a infração for criada| ID, assunto, data e email_resposavel. |guarda_dados():void|
|Pernalidade | Classe que representa a pernlidade que será atribuida ao pernalizado, no caso o aluno, essa infração segue  como uma das mais importates dentro do sitema, já que ela que será a reposavel pela emitissção real da infraçõ.| ID, nivel_penalidade, descricao, prazo e satatus| atualizar_status(): boolean,  emitir_documento(): boolean e guarda_dados_pernalidade():void|
|Assinatura |classe resposavel por aramzena o documento que será enviadao ao resposavel e por guarda a assinatura do mesmo, além de servir como elemento chave para o inicio da aplicação da pernalidade própriamnete dita.| ID, assinatura_resposavel, data e status | receber_assinatura(): boolean, Guarda_no_registro(): boolean e atualizar_status(): boolean|
| Aplicacao de pernalidade|  calsse que serve como a monitorara da pernalidade da infracção que constatimente será atualizada de arcodo com o prazo estimado pela direção.| status.| historico_infrac(): boolean e atulaizacao_de_prazo(): boolean|
# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Pessoa|nome|String(100)|Nome completo da pessoa.|Obrigatório|
||email|String(100)|Email para login e notificações.|Obrigatório,Único|
||Cpf| INT| mercanismo único entre cada usuario, servindo como atributo sercúdario ou prímario para login.|Obrigátorio e único.|
||||||
|Aluno|matricula|String(50)|Matrícula única do aluno.|Chave primária|
||||||