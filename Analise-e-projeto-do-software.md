Projeto Arquitetural:
O sistema adota a arquitetura Cliente-Servidor. O aplicativo mobile (cliente), desenvolvido em Kotlin, é responsável pela interface do usuário e pela lógica de apresentação. Ele se comunica via requisições HTTP com um backend (servidor), que centraliza a lógica de negócios, o acesso ao banco de dados e a autenticação dos usuários. O backend foi desenvolvido com uma API RESTful, expondo endpoints para cada funcionalidade (ex: /login, /quizzes, /historico).

Projeto de Componentes:
O software foi modularizado nos seguintes componentes principais:

Módulo de Autenticação: Responsável por gerenciar o cadastro, login e logout de usuários. Inclui as telas de UI e os serviços que se comunicam com a API de autenticação.

Módulo de Quizzes: Encarregado de buscar e exibir a lista de quizzes disponíveis para o usuário.

Módulo de Jogo (Gameplay): Contém a lógica central do quiz, incluindo a apresentação das perguntas, a captura das respostas do usuário e o cálculo do placar final.

Módulo de Histórico: Responsável por buscar e apresentar os resultados anteriores do usuário logado.