# Fluxo_de_Conversa_Personalizado_no_Microsoft_Copilot_Studio

###Criar Fluxo de Conversa Personalizado no Microsoft Copilot Studio.

###O objetivo deste projeto é criar um Fluxo de Conversa Personalizado no Microsoft Copilot Studio, aplicando o conhecimento adquirido ao longo do curso. O projeto explorará instruções, tópicos, personalização de mensagens de erro e ajustes de respostas geradas por IA.
---

**Segue passo de criação e configuração de agente "Agente" Microsoft Copilot Studio.**

Ao criar um "Agente" é possível optar por criar do zero ou algum modelo já existente:

![alt text](IMAGEM_01.png)
---

Criação de "Agente":
 
- Itens de modelagem do "Agente"
    - Idioma
    - Nome
    - Ícone
    - Descrição
    - Instruções
    - Outros ...

![IMAGEM 02](IMAGEM_02.png)

Todos os itens feito na criação (modelagem) pode ser alterado conforme construção do "Agente".

---

O "Agente" criado é disponibilizado para uso na pagina de "Agentes" do Microsoft Copilot Studio:

![IMAGEM 03](IMAGEM_03.png)
---

Basta selecionar o "Agente" para realizar as demais configurações que definirá as ações e comportamento do "Agente":

![IMAGEM 04](IMAGEM_04.png)
---

As "instruções" é um importante etapa na criação do "Agente", que pode ser editada conformo modelagem do "Agente", funciona como uma base de comportamento e direcionamento do "Agente" em construção:

IMAGEM 05
---

O “conhecimento” no Copilot Studio é onde fica armazenados as informações que o "Agente" utiliza para responder perguntas e dar suporte ao usuário. Essa informações pode ser documentos, sites de consulta, banco de dados e outros meios de pesquisa para oferecer respostas a IA (Inteligencia Artificial): 

IMAGEM 06

Segue documentação utilizada como arcabouço de resposta do "Agente": O objetivo deste projeto é criar um Fluxo de Conversa Personalizado no Microsoft Copilot Studio, aplicando o conhecimento adquirido ao longo do curso. O projeto explorará instruções, tópicos, personalização de mensagens de erro e ajustes de respostas geradas por IA.

DOCUMENTO 

Os "tópicos" são fluxos de conversa estruturados pelo operador do "Agente" para melhorar a experiencia do usuário em diferentes cenários como roteiros de conversa que direcionam o "Agente" para cumprir tarefas específicas, garantindo uma interação estruturada e eficiente. Em "tópicos" existem dois tipos o de Sistema e o Personalizado, onde:

Tópicos Personalizados:  
    - Criados manualmente pelo criador do agente.
    - Usados para tratar objetivos específicos.

IMAGEM 07

Exemplo de estrutura de um tópico personalizado:
    - Gatinho: palavra chaves para ativação do tópico que deseja executar
        - Palavras chaves podem gerar conflitos com outros tópicos caso repetidos  

    - Mensagem são resposta manual e programadas para usuário apos satisfação de alguma etapa do tópico

IMAGEM 08

    - Perguntas são questionamento ao usuário passível de armazenamento de dados por variáveis, Exp (Var1)
        - Em perguntas temos uma área chamada "Identificar" correspondente como uma entidade "Entidade" capaz de personalizar o comportamento de uma resposta do usuário em critérios abordados durante futuramente 

IMAGEM 09

    - Na pergunta CPF, o "Identificar" foi uma "Entidade" criada para armazena somente dados numéricos conforme regra

IMAGEM 10

    - Segue uma "Entidade" criada exclusivamente para registra sequencia de 11 dígitos numéricos ara CPF

IMAGEM 11

Segue mais um exemplo de tópico personalizado:

IMAGEM 12

    - Gatilho

IMAGEM 13

    - Aqui temos uma pergunta com novo "Identificar" que permite pré-selecionar múltiplas respostas em um circuito fechado ampliando o horizonte de possibilidade

IMAGEM 14

    - Conforme respostas diferentes resposta ao usuário

IMAGEM 15

    - Ao fim o usuário é direcionado a um tópico pré-definido, existe muitas outras ramificações e comportamento não abordados nos tópicos que alteram a dinâmica e experiencia do usuário

IMAGEM 16