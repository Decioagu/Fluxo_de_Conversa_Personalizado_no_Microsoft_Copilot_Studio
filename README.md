# Fluxo_de_Conversa_Personalizado_no_Microsoft_Copilot_Studio

### Criar Fluxo de Conversa Personalizado no Microsoft Copilot Studio.

### O objetivo deste projeto é criar um Fluxo de Conversa Personalizado no Microsoft Copilot Studio, aplicando o conhecimento adquirido ao longo do curso. O projeto explorará instruções, tópicos, personalização de mensagens de erro e ajustes de respostas geradas por IA.
---
**Segue passo de criação e configuração de agente "Agente" Microsoft Copilot Studio.**

Ao "Criar" um "Agente" é possível optar por criar do zero ou algum modelo já existente:

![alt text](IMAGEM_01.png)
---

Criação de "Agente":
 
- Itens iniciais de modelagem do "Agente"
    - Idioma
    - Nome
    - Ícone
    - Descrição
    - Instruções
    - Outros ...

![IMAGEM 02](IMAGEM_02.png)

Todos os itens feito na criação (modelagem) pode ser alterado conforme construção do "Agente".

---

O "Agente" criado é disponibilizado para uso na pagina de "Agentes" do Microsoft Copilot Studio. Basta selecionar o "Agente" para realizar as demais configurações que definirá as ações e comportamento do "Agente":

![IMAGEM 03](IMAGEM_03.png)
---

A "Descrição" é um um texto informativo utilizado para apresentar informações explicativas ao usuário, como foco em informar, não em coletar dados no fluxo da conversa do "Agente".

![IMAGEM 04](IMAGEM_04.png)
---

As "Instruções" são um importante etapa na criação do "Agente", que pode ser editada conformo modelagem do "Agente", funciona como uma base de comportamento e direcionamento do "Agente" em construção:

![IMAGEM 05](IMAGEM_05.png)
---

O “Conhecimento” no Copilot Studio é onde fica armazenados as informações que o "Agente" utiliza para responder perguntas e dar suporte ao usuário. Essa informações pode ser documentos, sites de consulta, banco de dados e outros meios de pesquisa para oferecer respostas a IA (Inteligencia Artificial): 

![IMAGEM 06](IMAGEM_06.png)

Segue documentação utilizada como arcabouço de resposta do "Agente": [Arquivo em texto docx](<Fluxo de Funcionamento para Cadastramento de Pacotes de Viagem.docx>)

---

Os "Tópicos" são fluxos de conversa estruturados pelo operador do "Agente" para melhorar a experiencia do usuário em diferentes cenários como roteiros de conversa que direcionam o "Agente" para cumprir tarefas específicas, garantindo uma interação estruturada e eficiente. Em "Tópicos" existem dois tipos "Personalizado" e de "Sistema", onde:

- Tópicos "Personalizados":  
    - São criados manualmente pelo desenvolvedor do "Agente";
    - Usados para tratar objetivos específicos mensagens, perguntas e ações conforme o cenário.

![IMAGEM 07](IMAGEM_07.png)

Exemplo de estrutura de um "Tópico Personalizado":

- Cadastro
    - Gatinho: palavra chaves para ativação do tópico que deseja executar
        - Palavras chaves podem gerar conflitos com outros tópicos caso repetidas 

    - Mensagem: são textos que o "Agente" envia ao usuário durante a conversa, apos satisfação de alguma etapa do tópico

![IMAGEM 08](IMAGEM_08.png)

- Perguntas: são questionamento ao usuário passível de armazenamento de dados por variáveis, Exp (Var1)
    - Em pergunta temos uma área chamada "Identificar" correspondente a uma "Entidade" capaz de personalizar o comportamento de uma pergunta 

![IMAGEM 09](IMAGEM_09.png)

- Na pergunta CPF, o "Identificar" foi uma "Entidade" criada para armazena somente dados numéricos conforme regra personalizada

![IMAGEM 10](IMAGEM_10.png)

- Segue uma "Entidade" criada exclusivamente para registra sequencia de 11 dígitos numéricos para CPF

![IMAGEM 11](IMAGEM_11.png)

Segue mais um exemplo de tópico personalizado:

![IMAGEM 12](IMAGEM_12.png)

- Gatilho
- Mensagem

![IMAGEM 13](IMAGEM_13.png)

- Aqui temos uma pergunta com novo "Identificar" que permite pré-selecionar múltiplas respostas em um circuito fechado ampliando o horizonte de possibilidade
    - Rio de Janeiro
    - São Paulo
    - Minas Gerais

![IMAGEM 14](IMAGEM_14.png)

- Conforme resposta do usuário segue diferentes conclusões ...

![IMAGEM 15](IMAGEM_15.png)

- Ao fim o usuário é direcionado a um tópico pré-definido "Cadastro" já explicado acima, entretanto existe muitas outras possibilidades não abordados neste tópicos que alteram a dinâmica e experiencia do usuário.

![IMAGEM 16](IMAGEM_16.png)

- Tópicos "Sistema":  
    - Já vêm prontos no Copilot Studio e cuidam de funcionalidades básicas do "Agente";
    - Garantem que o "Agente" tenha sempre uma resposta mesmo sem personalização;
    - Um tópico de "Sistema" não pode ser excutido pelo desenvolvedor, porem é possível personalizar seu comportamento, ações e respostas. 



Exemplo de estrutura de "Tópico Sistema":

- O tópico de sistema “Conversation Start” no Copilot Studio é o responsável por iniciar a conversa do "Agente" com o usuário.

![alt text](IMAGEM_17.png)

- Personalizando mensagem do tópico “Conversation Start”

![alt text](IMAGEM_18.png)

- Realização de teste do "Agente" (mensagem personalizada do tópico “Conversation Start”)

![alt text](IMAGEM_19.png)

- O tópico de sistema “Conversational boosting” no Copilot Studio é o responsável por responder conteúdo de fontes externas de conhecimento e dar respostas mais completas quando o "Agente" não encontra a resposta em seus "Tópicos Personalizados".

![alt text](IMAGEM_20.png)

- Gatinho
- Criar respostas generativas
    - IA generativa (Copilot) para redigir uma resposta personalizada ao usuário, quando o "Agente" não encontra a resposta em seus "Tópicos Personalizados".

![alt text](IMAGEM_21.png)

- É possível manipular a IA generativa conforme “Fontes de dados”, permitindo que o desenvolvedor direcione onde a IA pode buscar as informações que usará para gerar as respostas.

![alt text](IMAGEM_22.png)

- Personalizando mensagem do tópico “Conversational boosting”



- Mensagem personalizada

