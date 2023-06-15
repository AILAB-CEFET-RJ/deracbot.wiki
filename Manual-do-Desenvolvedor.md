Manual do Desenvolvedor - Projeto DeracBot

1. Visão geral:
   O Projeto DeracBot é um chatbot desenvolvido para atender os alunos da instituição CEFET-RJ (Campus Maracanã) e auxiliar no cadastro de requisições de isenção de disciplinas. O chatbot é integrado com diferentes componentes e recursos, incluindo Node.js, Firebase, Google Cloud Functions, Google Firestore Emulator, Google DialogFlow ES e a infraestrutura do Facebook.

2. Componentes e recursos utilizados:
   a) Node.js: O projeto utiliza a versão 18.16.0 do Node.js como ambiente de execução para o desenvolvimento do chatbot. O Node.js é uma plataforma baseada em JavaScript que permite a construção de aplicativos de rede escaláveis e de alta performance.

   b) NPM: O NPM (Node Package Manager) na versão 9.7.1 é utilizado para gerenciar as dependências e pacotes do projeto DeracBot. Ele permite a instalação e gerenciamento de bibliotecas e módulos necessários para o desenvolvimento do chatbot.

   c) Emuladores do Firebase: Os emuladores do Firebase são usados durante o processo de desenvolvimento e homologação do chatbot. Os emuladores permitem simular e testar as funcionalidades do Firebase localmente antes de implantá-las em produção. Você pode encontrar mais informações sobre os emuladores do Firebase em: https://firebase.google.com/docs/functions/get-started?hl=pt-br



   d) Google Cloud Functions: O Google Cloud Functions é um serviço de computação em nuvem que permite a execução de código sem a necessidade de provisionar ou gerenciar servidores. No Projeto DeracBot, o Google Cloud Functions é utilizado para implantar e executar a lógica do chatbot no ambiente de produção.

   e) Google Firestore Emulator: O Google Firestore Emulator é uma ferramenta que permite simular o ambiente do Firestore localmente. Ele é utilizado durante o desenvolvimento e teste do chatbot para interagir com o banco de dados Firestore sem precisar acessar a infraestrutura em nuvem.

   f) Google DialogFlow ES: O Google DialogFlow ES (Enterprise Edition) é uma plataforma de desenvolvimento de chatbots e agentes de conversação baseada em aprendizado de máquina. Ele é utilizado no Projeto DeracBot para processar as intenções e entidades das mensagens dos usuários e fornecer respostas adequadas. O DialogFlow ES é integrado com o chatbot para criar uma experiência de conversa interativa e inteligente.

   g) Infraestrutura do Facebook: O chatbot desenvolvido no Projeto DeracBot é integrado com a infraestrutura do Facebook para fornecer suporte aos usuários por meio do Messenger. Isso permite que os alunos interajam com o chatbot por meio da plataforma do Facebook.

H) Google Cloud - Google Cloud Console Logs

3. Fluxo de integração dos componentes:
   O fluxo de integração dos componentes no Projeto DeracBot é o seguinte:

   a) Configuração do ambiente de desenvolvimento:
      - Instale o Node.js na versão 18.16.0.
      - Configure o ambiente de desenvolvimento Node.js.
      - Instale o NPM na versão 9.7.1.
      - Crie um novo diretório para o projeto DeracBot e inicialize um novo projeto Node.js.

   b) Configuração

 dos emuladores do Firebase:
      - Siga as instruções do guia fornecido no link https://firebase.google.com/docs/functions/get-started?hl=pt-br para instalar e configurar os emuladores do Firebase.
      - Utilize os emuladores para simular as funcionalidades do Firebase localmente durante o desenvolvimento e homologação do chatbot.

   c) Implementação do chatbot:
      - Utilize o Google DialogFlow ES para criar e configurar o agente de conversação do chatbot.
      - Implemente a lógica de processamento das mensagens do usuário e respostas adequadas no chatbot usando o Node.js e o DialogFlow ES.
      - Integre o chatbot com o Firebase para armazenar e recuperar dados relacionados às requisições de isenção de disciplinas.

   d) Implantação do chatbot no Google Cloud Functions:
      - Faça o deploy do código do chatbot no Google Cloud Functions para torná-lo acessível em produção.
      - Configure as permissões necessárias para garantir que o chatbot possa interagir com o Firebase e outros serviços do Google Cloud Platform, se necessário.

   e) Integração com a infraestrutura do Facebook:
      - Configure o chatbot para se integrar com a infraestrutura do Facebook, utilizando o Messenger como canal de comunicação com os usuários.
      - Siga as instruções fornecidas pela documentação do Facebook para configurar e implantar o chatbot na plataforma.

4. Considerações finais:
   O manual do desenvolvedor fornece uma visão geral dos componentes e recursos utilizados no Projeto DeracBot, bem como o fluxo de integração entre eles. Certifique-se de seguir as instruções e documentações fornecidas por cada componente para uma integração correta e eficiente. Lembre-se de ajustar as versões e configurações de acordo com as necessidades específicas do projeto.

Anotações Facebook:
Criar conta do Google
"Assinar" plano Spark pra usar os módulos citados do google
Criar conta no Facebook
Criar conta no developers.facebook.com
Criar APP no FB: developers.facebook.com/apps/
(outro)
Em developers.facebook.com/apps/<app_name/add clicar em (Messeger)
Passo Opcional: Cadastrar no app do Facebook uma conta do facebook para quem for testar o app. Ou usar a mesma conta do ADMIN.
Em https://developers.facebook.com/apps/<app_name>/messenger/settings/, adicionar uma página
![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/6805c8cf-fb9f-46ce-a257-83752e44cb74)
Criar página para o APP do FB (Meta)
Após criar página, voltar no link e linkar a página no app.
Garantir que o APP tenha permissão na página
Na primeira vez que for vincular uma página ao APP, é necessário enviar a integração para avaliação de login:
![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/4eda545f-0e33-4476-8fa7-d8fd3ded2ed5)
Certifique-se de marcar o toggle. Sucesso:
![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/55cc25c1-1b34-4f28-87d7-a2c407f33abe)
Depois disso, clique em "gerar token".
Utilize o token gerado para "alimentar" o campo "Messenger from Facebook" na página do DialogFlow (https://dialogflow.cloud.google.com/#/agent/<your_agent>/integrations) 

![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/8a0c7264-d482-42be-ac51-27711c73f0db)
Depois testar a integração.

![image](https://github.com/MLRG-CEFET-RJ/deracbot/assets/48729440/a7a86767-2bdb-4146-9c70-396ef7b11fec)







