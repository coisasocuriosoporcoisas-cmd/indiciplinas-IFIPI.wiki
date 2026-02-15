# Sistema de Gestão de Infrações - IFPI

## 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza **herança (Generalização)** para agrupar papéis de usuários e **associações** para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

---

## 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo, utilizando uma Superclasse responsável por organizar as Subclasses solicitadas.

<img width="2000" height="1000" alt="image" src="https://github.com/user-attachments/assets/693142ce-c757-4d85-a913-050309ec226f" />


### Componentes UML Utilizados:
* **Superclasse:** Representa a pessoa física, permitindo maior visibilidade e entendimento do fluxo para o usuário.
* **Classes Abstratas:** Representam objetos (físicos ou conceituais) do mundo real, facilitando a futura implementação.
* **Representação de Setas:** Conectam corretamente cada classe à sua correspondente seguindo os padrões da linguagem.
* **Generalização:** Aplicada para garantir que o fluxo seja lógico e adaptável a futuras expansões.

### Guia Visual de Notação:
* **Associações de Fluxo ($\rightarrow$):** Indicam as ações e o caminho dos dados. As ações dos funcionários no sistema seguem esta direção.
* **Composições ($\blacklozenge$):** Usadas para indicar dependência existencial. Exemplo: a classe `Notificação` depende da `Infração` para existir.
* **Herança ($\triangle$):** A relação entre a classe `Pessoa` e suas subclasses (`Aluno`, `Responsável`, `Professor`, `Coordenador` e `Direção`) utiliza setas com triângulos vazados para manter a hierarquia clara.

---

## 3. Catálogo de Classes

| Classe | Descrição | Atributos Principais | Métodos Principais |
| :--- | :--- | :--- | :--- |
| **Pessoa** | Superclasse abstrata para qualquer usuário. | Nome, e-mail, telefone, CPF | `login()` |
| **Aluno** | Estudante que cometeu a infração. | Matrícula, turma | `visualizar_infracao()` |
| **Responsável** | Representante legal do aluno. | Matrícula do aluno, parentesco | `assinar_documento()` |
| **Professor** | Responsável por relatar a ocorrência. | Matrícula, turma relacionada | `registrar_infracao()` |
| **Coordenador** | Responsável pela triagem e encaminhamento. | Matrícula, setor responsável | `averiguar_infracao()` |
| **Direção** | Instância final que determina a penalidade. | Matrícula de gestor | `emitir_penalidade()` |
| **Infração** | Registro detalhado da ocorrência. | Tipo, data, relato, status | `gerar_notificacao()` |
| **Registro_Infracao** | Estrutura de histórico para consulta. | Dados da infração (struct) | `dados_infracao()` |
| **Notificação** | Sistema de alertas para os envolvidos. | ID, assunto, data, e-mail | `guardar_dados()` |
| **Penalidade** | Sanção aplicada ao discente. | ID, nível, prazo, status | `emitir_documento()` |
| **Assinatura** | Validação digital do documento. | ID, hash, data, status | `receber_assinatura()` |
| **Aplicacao_Penalidade** | Monitoramento da execução da sanção. | Status, prazo | `historico_infracao()` |

---

## 4. Dicionário de Dados

### 4.1 Entidades de Identificação (Herança de Pessoa)

| Atributo | Tipo | Descrição | Regras/Restrições |
| :--- | :--- | :--- | :--- |
| `nome` | String | Nome completo do usuário. | Obrigatório. |
| `email` | String | Endereço eletrônico. | Único e obrigatório. |
| `cpf` | String | Cadastro de Pessoa Física. | Único (11 dígitos). |
| `matricula` | String | Identificador institucional. | Chave Primária. |
| `parentesco` | String | Vínculo familiar. | Ex: Pai, Mãe, Tutor. |

### 4.2 Entidades de Registro e Fluxo

| Atributo | Tipo | Descrição | Regras/Restrições |
| :--- | :--- | :--- | :--- |
| `tipo` | String | Natureza da ocorrência. | Leve, Média ou Grave. |
| `data` | Date | Data do fato. | Não aceita data futura. |
| `status` | Enum | Estado da análise. | Pendente, Em Análise, Finalizado. |

### 4.3 Entidades de Penalidade e Validação

| Atributo | Tipo | Descrição | Regras/Restrições |
| :--- | :--- | :--- | :--- |
| `nivel` | Int | Gravidade da punição. | Escala institucional. |
| `prazo` | Date | Data limite da sanção. | Deve ser > data atual. |
| `hash` | String | Assinatura digital. | Gerado após validação. |
| `status` | Boolean | Confirmação de leitura/assinatura. | True (OK) / False (Pendente). |

---
> **Nota:** Este documento visa modernizar o ciclo de vida das infrações no IFPI, garantindo transparência e agilidade no processo educativo.