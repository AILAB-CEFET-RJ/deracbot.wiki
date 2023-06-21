# Manual do Desenvolvedor - Projeto DeracBot

## 1. Visão geral:
O Projeto DeracBot é um chatbot desenvolvido para atender os alunos da instituição CEFET-RJ (Campus Maracanã) e auxiliar no cadastro de requisições de isenção de disciplinas. O chatbot é integrado com diferentes componentes e recursos, incluindo Node.js, Google Cloud Functions, Google Cloud Firestore, Google DialogFlow ES e a infraestrutura do Facebook.

## 2. Componentes e recursos utilizados:

   a) [Node.js](https://nodejs.org/en): O projeto utiliza a versão 18.16.0 do Node.js como ambiente de execução do chatbot. O Node.js é uma plataforma baseada em JavaScript que permite a construção de aplicativos de rede escaláveis e de rápida implementação.

   b) [NPM](https://www.npmjs.com): O NPM (Node Package Manager) na versão 9.5.1 é utilizado para gerenciar as dependências e pacotes do projeto DeracBot. Ele permite a instalação e gerenciamento de bibliotecas e módulos necessários para a execução do chatbot.

   c) [Firebase Local Emulator Suite](https://firebase.google.com/docs/emulator-suite?hl=pt-br): O Conjunto de Emuladores Locais do Firebase é um aglomerado de instrumentos sofisticados voltado para desenvolvedores que desejam construir e experimentar aplicativos de forma local utilizando recursos como Cloud Firestore, Cloud Functions (Beta), etc. Este conjunto dispõe de uma interface de usuário aprimorada, facilitando o lançamento de sua produção e a rápida elaboração de protótipos. 

   d) Google Cloud Functions:  é um serviço de computação em nuvem que permite a execução de código sem a necessidade de provisionar ou gerenciar servidores. No Projeto DeracBot, o Google Cloud Functions é utilizado para implantar e executar a lógica do chatbot no ambiente de produção.

   e)  Google Cloud Firestore:  é um serviço de banco de dados NoSQL orientado a documentos, altamente flexível e escalável, fornecido pela Google como parte de sua plataforma Google Cloud. Ele é projetado para armazenar, sincronizar e consultar dados para aplicativos web, móveis e de servidor em escala global. A sua estrutura de dados baseada em documentos, juntamente com a escalabilidade automática e as robustas regras de segurança integradas, o tornam uma opção atraente para o desenvolvimento de aplicativos modernos.

   f) Google DialogFlow ES:  é uma plataforma de desenvolvimento de chatbots e agentes de reconhecimento de linguagem natural baseada em aprendizado de máquina. Ele é utilizado no Projeto DeracBot para processar as intenções e entidades das mensagens dos usuários e fornecer respostas adequadas. O DialogFlow ES é integrado com o chatbot para criar uma experiência de conversa interativa e inteligente.

   g) API de chat do Facebook: O chatbot desenvolvido no Projeto DeracBot é integrado com a API do Facebook para fornecer suporte aos usuários por meio do Messenger. Isso permite que os alunos interajam com o chatbot por meio da plataforma do Facebook.

   h) [Google Cloud -  Console Logs](https://console.cloud.google.com/logs/): É uma interface que permite

 visualizar os logs dos outros componentes do google. Especialmente útil para depurar erros de conexão e saída do console do Google Cloud Functions. 

## 3. Fluxo de integração dos componentes:
O fluxo de integração dos componentes no Projeto DeracBot é o seguinte:

   a) Configuração do ambiente de desenvolvimento:
      - Instale o Node.js na versão 18.16.0.
      - Configure o ambiente de desenvolvimento Node.js.
      - Instale o NPM na versão 9.7.1.
      - Fazer o download do repositório  do  projeto DeracBot.
      - Instalar as dependências do projeto com NPM.

   b) Configuração do Firebase Local Emulator Suite:
      - A configuração já está presente no repositório.
      - Utilize os emuladores para simular as funcionalidades do Firebase localmente durante o desenvolvimento e homologação do chatbot.

   c) Implementação do chatbot:
      - Utilize o [Google DialogFlow ES](https://dialogflow.cloud.google.com/#/agent/deracbot-9da9f/intents) para criar e configurar o agente de conversação do chatbot usando os [intents](https://cloud.google.com/dialogflow/es/docs/intents-overview?hl=pt-br).
      - Implemente a lógica de [fullfilment](https://cloud.google.com/dialogflow/es/docs/fulfillment-overview?hl=pt-br) das mensagens do usuário e respostas adequadas na função exposta no Google Cloud Functions usando o Node.js. 
      - Integre o Google Cloud Functions com o Google Cloud Firestore para armazenar e recuperar dados relacionados às requisições de isenção de disciplinas.

   d) Integração com a API de chat do Facebook:
      - Configure o chatbot para se integrar com a API de chat do Facebook, utilizando o Messenger como canal de comunicação com os usuários.
      - Siga as instruções fornecidas pela [documentação do Facebook](https://developers.facebook.com/docs/messenger-platform/) para configurar e implantar o chatbot na plataforma.
      - [Vídeo Tutorial](https://www.youtube.com/watch?v=PgR4YenQNGk)

## 4. Deploy
   - Logando na sua conta Google, acesso o site do [Firebase](https://console.firebase.google.com/)
   - Clique em começar.
   ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/be06963e-63cd-4af2-b02f-36df6f090678)
   - Clique em criar projeto.
   ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/0e66b546-0f50-4db7-9e9e-58c75ac3cbb8)
   - Preencha os dados e crie o projeto.
   ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/a10a7be6-e024-43a3-b642-fb31cd735372)
   - Ativar o Google Analytics é opcional.
   ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/28d440ac-2a86-4c68-9ffe-4031d98c6946)


   - Seu Projeto está criado. Clique em continuar.
   ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/80d8ac45-8f16-4da2-851a-c3ffcb49d8be)
   - Selecione criação e depois Firestore Database. E depois em criar banco de dados.
   ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/40950182-3df5-49a8-a2a3-3c97ebec6633)
   - Selecione a opção iniciar em modo de testes. Selecione o local mais próximo da sua região e ative o banco de dados.
   ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/473544aa-ef9e-4bc8-b29d-de0ac0f9a23b)
   - Em seguida, acesse este [link](https://dialogflow.cloud.google.com/#/login)
   ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/331092a8-1b56-4c1d-95af-6347cd077154)
   - Faça login com a mesma conta utilizada anteriormente e aceite os termos de contrato.
   ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/cc8332f5-156a-4412-b496-ad420abf502e)
   - Clique em Create Agent, modifique o idioma para PT-BR e fuso-horário GMT-3 e selecione o mesmo projeto criado no Firebase. Por fim, clique em create.
   ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/38de6b93-f427-4d91-ba49-b705a572da9f)
   - No menu da engrenagem ao lado do nome do agente, selecione a aba Export and Import.
   ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/8b3ee623-16d4-4bcd-a752-a7c2cf2a7c14)
   - Clique em Restore from Zip.
   ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/6b8e2b18-2564-47e3-991a-5a71dcad10a0)
   - Nessa tela, selecione o arquivo DeracBot_1.0.zip dentro da pasta Assets no repositório.
   ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/b3ae6fa8-b3dd-41fb-9088-3474cba2a61f)
   - Digite RESTORE no espaço em branco e clique em RESTORE.
   ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/157b0b46-9edd-4d78-a422-69308020da56)
   - Agora vamos configurar o Backend. Baixe o repositório em sua máquina.
   - Execute o passo a passo da instalação descrito no Readme. 
   - Quando estiver nessa tela, significa que os emuladores estão rodando com sucesso em seu ambiente de desenvolvimento:
   ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/e7ef4cc2-beda-485b-9cc9-b5756ba46db8)
   - De volta no painel do DialogFlow, Garantir que a URL aponte para a função (path + servidor) exposto pelo Google Cloud Function Emulator. Após isso, clicar em SAVE. 
   ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/9ab22614-3a8d-4c4d-9614-8057c8bf1a48)
   - Após esses passos serem concluídos, é possível testar o agente na caixa try it now. 
   ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/fb1773bf-ffb5-4978-a22a-cb4d697852e5)




1. Criar conta no Facebook
2. Criar conta no developers.facebook.com
3. Criar APP no FB: developers.facebook.com/apps/ (outro)
4. Em developers.facebook.com/apps/<app_name>/add, clicar em (Messenger)
5. Passo Opcional: Cadastrar no app do Facebook uma conta do Facebook para quem for testar o app. Ou usar a mesma conta do ADMIN.
6. Em https://developers.facebook.com/apps/<app_name>/messenger/settings/, adicionar uma página
   ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/6805c8cf-fb9f-46ce-a257-83752e44cb74)
7. Criar página para o APP do FB (Meta)
8. Após criar página, voltar no link e linkar a página no app.
9. Garantir que o APP tenha permissão na página
10. Na primeira vez que for vincular uma página ao APP, é necessário enviar a integração para avaliação de login:
    ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/4eda545f-0e33-4476-8fa7-d8fd3ded2ed5)
11. Certifique-se de marcar o toggle. Sucesso:
    ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/55cc25c1-1b34-4f28-87d7-a2c407f33abe)
12. Depois disso, clique em "gerar token".
13. Utilize o token gerado para "alimentar" o campo "Messenger from Facebook" na página do DialogFlow (https://dialogflow.cloud.google.com/#/agent/<your_agent>/integrations)
    ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/8a0c7264-d482-42be-ac51-27711c73f0db)
14. Depois teste a integração.
    ![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/a7a86767-2bdb-4146-9c70-396ef7b11fec)

 

## 5. Diagrama de Fluxo do Projeto
      -Em verde, as ações/decisões do agente. E em azul, as ações/decisões do usuário.

    
![DiagramaFluxo drawio](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/b96df895-b019-4a48-b9f2-5b8c560fa5f1)


## 6. Considerações finais:
O manual do desenvolvedor fornece uma visão geral dos componentes e recursos utilizados no Projeto DeracBot, bem como o fluxo de integração entre eles. Certifique-se de seguir as instruções e documentações fornecidas por cada componente para uma integração correta e eficiente. Lembre-se de ajustar as versões e configurações de acordo com as necessidades específicas do projeto.







