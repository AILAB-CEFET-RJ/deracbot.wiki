# Primeiramente, o usuário deve se certificar de ter uma matrícula  na instituição CEFET-RJ. 

***

1. Dito isto, o usuário iniciará uma conversa com o _**DeracBot**_.

2. Ao iniciar a conversa com o DeracBot, o bot irá perguntar o Usuário o que o mesmo deseja fazer. Caso o sistema esteja fora o ar, o _**DeracBot**_ vai informar ao usuário com uma mensagem padrão.

3. O usuário  terá 2 opções: **"Escolher fazer uma nova isenção"** ou **"Escolher fazer uma consulta"**. 

* > Caso o usuário escolha a opção "Escolher fazer uma consulta", o usuário irá informar sua matrícula e o **_DeracBot_** irá realizar uma busca para ver se existem requisições no nome do aluno matriculado. Caso não exista, o DeracBot responde informando que não há requisições cadastradas. Caso exista, o DeracBot responde com dados da última requisição de isenção.

* > Caso o usuário escolha a opção "Escolher fazer uma nova isenção", o DeracBot irá verificar se já existe uma requisição nessa matrícula. Caso já exista, O DeracBot responde que não é possível requisitar outra isenção com uma já aberta. Caso o contrário abrirá uma requisição para a matrícula do usuário.  

4. Com a requisição aberta, o DeracBot irá perguntar em qual curso você deseja pedir a isenção. 
* > Caso você não saiba informar o curso, o DeracBot responde com uma lista de cursos e requisita o usuário inserir um. e depois o Deract bot irá responder com uma lista de disciplinas do curso
Caso você informe o curso, O DeracBot responde  com uma lista de disciplinas do curso.

5. O DeracBot irá requisitar que você escolha pelo menos uma disciplina dessa lista. 
* > Caso contrário, O DeracBot responde requisitando pelo menos uma disciplina. Com ao menos uma disciplina selecionada, o DeracBot irá validar as disciplinas inseridas e responder requisitando confirmação do usuário.

6. Com a confirmação positiva do usuário, o DeracBot irá responder requisitando o upload da  estrutura curricular do usuário.

7. Com a inserção e envio da estrutura curricular, o DeracBot responde com mensagem de envio com sucesso.



