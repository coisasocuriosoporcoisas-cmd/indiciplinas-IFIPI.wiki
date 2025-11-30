# 1-Identifique as classes(Atributos e Comportamentos) do problema Infrações Disciplinares.

<img width="609" height="308" alt="image" src="https://github.com/user-attachments/assets/43273b6b-51cc-481c-adbf-0a3ee550f494" />


Aluno, possui os atributos: matrícula_aluno- chave primária atributo essencial que permite diferenciar o aluno dos demais. nome_aluno- Como o próprio nome diz, se tratar do nome completo do aluno. A partir do momento em que o  aluno  comete a infração,  o professor relatará no sistema SUAP, através disso,  o aluno poderá acompanhar seu processo(método aluno).



Responsável, ele possui os atributos: CPF_do_responsável- atributo que será a chave de entrada do responsável no sistema. atributo aluno(s)_relacionado(s)- neste atributo está associado ao(s) aluno(s)  ao qual  o responsável terá relação.   Quando a infração é cometida, é enviado uma  notificação  via e-mail ou whatsapp, permitindo assim, que o responsável   fique ciente da situação, além disso, poderá acompanhar(método responsável) o processo via SUAP através de seu CPF e data de nascimento. 


Professor, têm os atributos: id_professor- o número de identificação do professor(o seu cadastro único na instituição). Seus métodos são: relatar inflação, ele informa no campo do aluno o que o infrator  fez é encaminhar a direção, podendo visualizar é editá-la, caso acabe cometendo um erro.
 
Direção, o atributo nome reitor(a), em resumo o nome completo da reitora atual. seus métodos são:  a averiguação do relato, depois disso emitir um documento ao pai, após a confirmação do pai, a  penalidade  é aplicada 




# 2-Escolha um comportamento para descrever a LÓGICA DE RESPONSABILIDADE.


R: O responsável, recebe a notificação , logo após o  relato que o professor emitir a direção, sobre a infração cometida pelo aluno, o pai via e-mail ou whatsapp, receber  uma mensagem,  relatando:  o que ocorreu, como ocorreu e a sugestão para o responsável acompanhar o processo via SUAP. 
o fluxo do comportamento segue os seguintes  pontos: 
Objetivo: entregar  notificação ao pai.
Passo 1: O  relato emitido pelo professor.
Passo 2:Inicialização  do processo no sistema.
Passo 3: Gerar mensagem ao pai, que se tornará a notificação, como forma do pai fique ciente  do ocorrido.
Passo 4: Entregar a notificação ao pai via email/ whatsapp. 









# 3-Escolha uma classe para criar o Cartão CRC.


| classe | direção  |
|---|--|
|responsabilidades| colaboração|
|averiguar penalidade|  colaborador: professor colaboração: informar o que ocorreu.|
|emitir penalidade| colaborador:sistema (que terá as  regras da instituição.) colaboração:níveis de punições a penalidade. |
| aplicar penalidade|  colaborador: responsável  colaboração: assinatura do pai|
