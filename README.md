# Fluxo_de_Conversa_Personalizado_no_Microsoft_Copilot_Studio

### Criar Fluxo de Conversa Personalizado no Microsoft Copilot Studio.

### O objetivo deste projeto é criar um Fluxo de Conversa Personalizado no Microsoft Copilot Studio, aplicando o conhecimento adquirido ao longo do curso. O projeto explorará instruções, tópicos, personalização de mensagens de erro e ajustes de respostas geradas por IA.
---
**Segue passo de criação e configuração de agente "Agente" Microsoft Copilot Studio.**

Ao "Criar" um "Agente" é possível optar por criar do zero ou algum modelo já existente:

![IMAGEM 01](IMAGEM_01.png)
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

![IMAGEM 17](IMAGEM_17.png)

- Personalizando mensagem do tópico “Conversation Start”

![IMAGEM 18](IMAGEM_18.png)

- Realização de teste do "Agente" (mensagem personalizada do tópico “Conversation Start”)

![IMAGEM 19](IMAGEM_19.png)

- O tópico de sistema “Conversational boosting” no Copilot Studio é o responsável por responder conteúdo de fontes externas de conhecimento e dar respostas mais completas quando o "Agente" não encontra a resposta em seus "Tópicos Personalizados".

![IMAGEM 20](IMAGEM_20.png)

- Gatinho
- Criar respostas generativas
    - Resposta generativa é o uso da IA (Inteligencia Artificial) para redigir uma resposta personalizada ao usuário, quando o "Agente" não encontra a resposta em seus "Tópicos Personalizados".

![IMAGEM 21](IMAGEM_21.png)

- É possível manipular a IA generativa conforme “Fontes de dados”, permitindo que o desenvolvedor direcione onde a IA pode buscar as informações que usará para gerar as respostas.
- Em "Fontes de conhecimento" é possível o desenvolvedor prioriza a IA a buscar respostas em fontes de base de dados já existente para montar as respostas generativas.

![IMAGEM 22](IMAGEM_22.png)

- "Pesquisa na Web" permite que o agente busque informações em sites públicos da internet quando não encontrar nada nas suas fontes internas.
- "Dados clássicos" permite que IA usar seus conhecimentos gerais, exemplos ChatGPT ou Copilot da Microsoft.
- "Nível de moderação de conteúdo" controla o quanto a IA deve filtrar conteúdos sensíveis ou inadequados antes de responder.

![IMAGEM 23](IMAGEM_23.png)

- Ainda em "Nível de moderação de conteúdo" é possível inserir um prompt de comando, que consiste em uma instrução, pergunta ou texto enviado para o modelo de IA para execução de uma tarefa ou resposta.

![IMAGEM 24](IMAGEM_24.png)

-  Também é possível customizar mensagens, perguntas e ações conforme o cenário.

![IMAGEM 25](IMAGEM_25.png)

![IMAGEM 26](IMAGEM_26.png)
---
---

## Após configurações do "Agente" segue teste de sua funcionalidade:

- Ao iniciar o teste já reconheço o tópico “Conversation Start” personalizado.

![TESTE 01](TESTE_01.png)

- Iniciando o teste com texto sem sentido, para ver resposta da IA (Inteligencia Artificial)

![TESTE 02](TESTE_02.png)

- Persisto no teste em realizar uma pergunta textualmente coerente porem fora do arquétipo (modelo) de "Agencia de viagens Decio" e o que eu pude perceber que a inteligencia artificial veio a recorrer ao documento do "Fluxo de Funcionamento Para Cadastramento de Pacotes de Viagem.docx" armazenado em "Conhecimento" do "Agente"

Arquivo em texto docx: [Fluxo de Funcionamento Para Cadastramento de Pacotes de Viagem](<Fluxo de Funcionamento para Cadastramento de Pacotes de Viagem.docx>)

![TESTE 03](TESTE_03.png)

- Ao solicitar cadastramento de nome, foi disparado um dos gatilhos do tópico personalizado "Cadastro"

![TESTE 04](TESTE_04.png)

- Ainda em "Cadastro" o mesmo foi remetido na pergunta do CPF onde foi imposta uma regra para cadastramento do mesmo, possibilitando o cadastramento de somente 11 dígitos numéricos

![TESTE 05](TESTE_05.png)

- O teste foi correspondido com sucesso pos o número do CPF não correspondia com a regra

![TESTE 06](TESTE_06.png)

- Em seguida foi imposto um número fictício de CPF onde correspondia com os 11 dígitos numéricos e com adicional de pontuação de "." e "-", o mesmo foi registrado com sucesso

![TESTE 07](TESTE_07.png)

- Para quebra de expectativas impus ao "Agente" uma nova expressão fora do arquétipo (modelo) de "Agencia de viagens Decio" para testar o comportamento da IA configurada no tópico "Conversational boosting"

![TESTE 08](TESTE_08.png)

- Mais uma vez o mesmo o mesmo aparentemente recorreu ao "Fluxo de Funcionamento Para Cadastramento de Pacotes de Viagem.docx"

Arquivo em texto docx: [Fluxo de Funcionamento Para Cadastramento de Pacotes de Viagem](<Fluxo de Funcionamento para Cadastramento de Pacotes de Viagem.docx>)

![TESTE 09](TESTE_09.png)

- Fluxo de Funcionamento Para Cadastramento de Pacotes de Viagem conforme arquivo DOCX

Arquivo em texto docx: [Fluxo de Funcionamento Para Cadastramento de Pacotes de Viagem](<Fluxo de Funcionamento para Cadastramento de Pacotes de Viagem.docx>)

![TESTE 10](TESTE_10.png)

- Ao sugerir informações, sou novamente orientado conforme "Fluxo de Funcionamento Para Cadastramento de Pacotes de Viagem.docx"

Arquivo em texto docx: [Fluxo de Funcionamento Para Cadastramento de Pacotes de Viagem](<Fluxo de Funcionamento para Cadastramento de Pacotes de Viagem.docx>)

![TESTE 11](TESTE_11.png)

- Fiz uma pergunta de sobre carro (fora do arquétipo) com a palavra viajar (dentro do arquétipo) para testar coerência de IA

![TESTE 12](TESTE_12.png)

- Ao solicitar realizar um pacote, foi disparado um dos gatilhos do tópico personalizado "Cadastro de Pacote de Viagem"

![TESTE 13](TESTE_13.png)

- Optei por selecionar Minas Gerais onde havia criado um loop

![TESTE 14](TESTE_14.png)

- Veja estrutura do loop em tópico "Cadastro de Pacote de Viagem"

![TESTE 99](TESTE_99.png)

- Selecionando a opção "Rio de Janeiro" o fluxo segue conforme determinado para o tópico de "Cadastro", onde é solicitado "Nome" e "CPF".

![TESTE 15](TESTE_15.png)

- Novamente foi testado os dígitos para cadastramento do CPF

![TESTE 16](TESTE_16.png)

- Desta vez ao inserir somente número o mesmo foi reconhecido e cadastrado, a AI incrementou no cadastro contato (telefone ou email) algo não solicitado no tópico "Cadastro", porem descrito no roteiro do "Fluxo de Funcionamento Para Cadastramento de Pacotes de Viagem.docx"

Arquivo em texto docx: [Fluxo de Funcionamento Para Cadastramento de Pacotes de Viagem](<Fluxo de Funcionamento para Cadastramento de Pacotes de Viagem.docx>)

![TESTE 17](TESTE_17.png)

- Adicionei caracteres sem sentido esperando um erro na nova variável "contato (telefone ou email)", porem era sempre remetido para "Fluxo de Funcionamento Para Cadastramento de Pacotes de Viagem.docx"

![TESTE 18](TESTE_18.png)

- Para simular um erro, foi necessário criar um gatilho simulação de erro para a entrada do tópico "Conversational boosting"

![TESTE 19](TESTE_19.png)

- Ainda assim fui remetido a uma explicação com basa no "Fluxo de Funcionamento Para Cadastramento de Pacotes de Viagem.docx"

Arquivo em texto docx: [Fluxo de Funcionamento Para Cadastramento de Pacotes de Viagem](<Fluxo de Funcionamento para Cadastramento de Pacotes de Viagem.docx>)

![TESTE 20](TESTE_20.png)

- E posterior mente ao próprio documento

![TESTE 21](TESTE_21.png)

- Por restringir o "Agente" a consultar a base de conhecimento "Fluxo de Funcionamento Para Cadastramento de Pacotes de Viagem.docx", na pratica diminuiu as chaces de erro de resposta, porem tornou a experiencia muito repetitiva ao mesmo tempo que muito coerente.

Arquivo em texto docx: [Fluxo de Funcionamento Para Cadastramento de Pacotes de Viagem](<Fluxo de Funcionamento para Cadastramento de Pacotes de Viagem.docx>)

![TESTE 22](TESTE_22.png)

