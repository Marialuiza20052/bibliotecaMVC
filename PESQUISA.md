Pesquisa Técnica – Sistema Biblioteca

Introdução

Durante o desenvolvimento do Sistema Biblioteca, utilizamos ASP.NET Core MVC, Entity Framework Core e SQLite. Apesar de já termos usado essas ferramentas na prática, é importante entender como elas funcionam por trás do sistema.

Nesta pesquisa, vou explicar os principais conceitos utilizados no projeto, como Injeção de Dependência, ORM, Migrations e também as vantagens e limitações do SQLite.

⸻

1. Injeção de Dependência (Dependency Injection)

A Injeção de Dependência é um recurso muito utilizado no ASP.NET Core para facilitar a comunicação entre as partes do sistema.

Pelo que entendi durante os estudos, ela serve para fornecer automaticamente os objetos que uma classe precisa utilizar. Em vez de criar esses objetos manualmente dentro do Controller, o próprio ASP.NET Core faz isso para nós.

Isso ajuda bastante porque deixa o código mais organizado e evita que uma classe fique muito dependente de outra.

Por exemplo, quando o Controller precisa acessar o banco de dados, ele recebe o DbContext já pronto através do construtor.

Além de deixar o código mais limpo, a Injeção de Dependência facilita a manutenção e os testes do sistema.

Ciclos de vida dos serviços

No ASP.NET Core existem três principais ciclos de vida:

Transient

Cria uma nova instância toda vez que o serviço é solicitado.

É indicado para serviços simples que não precisam guardar informações.

Scoped

Cria uma instância por requisição.

Durante uma mesma requisição, todos utilizam o mesmo objeto.

Esse é o ciclo normalmente utilizado pelo DbContext.

Singleton

Cria apenas uma instância para toda a aplicação.

Todos os usuários compartilham o mesmo objeto enquanto o sistema estiver em execução.

Por que o DbContext não deve ser Singleton?

O DbContext não foi criado para ser compartilhado por várias requisições ao mesmo tempo.

Se fosse Singleton, poderiam ocorrer conflitos entre usuários acessando o banco simultaneamente, além de possíveis erros de concorrência.

Por isso, o mais recomendado é utilizar o ciclo Scoped.

⸻

2. Entity Framework Core e ORM

O Entity Framework Core é uma ferramenta que facilita muito o trabalho com banco de dados.

Ele funciona como um ORM (Object Relational Mapping), que é uma tecnologia responsável por fazer a ligação entre as classes da aplicação e as tabelas do banco de dados.

Na prática, em vez de escrever vários comandos SQL manualmente, podemos trabalhar diretamente com objetos em C#.

Isso torna o desenvolvimento mais rápido e reduz a quantidade de erros.

Vantagens do ORM

As principais vantagens que percebi são:

* Menos código SQL escrito manualmente;
* Desenvolvimento mais rápido;
* Maior produtividade da equipe;
* Facilidade para manutenção do sistema;
* Melhor organização do projeto.

O que é Code-First?

A abordagem Code-First significa que primeiro criamos as classes da aplicação e depois o banco de dados é gerado automaticamente a partir delas.

Ou seja, o banco acompanha as alterações feitas no código.

Isso facilita bastante o desenvolvimento porque não precisamos criar tabelas manualmente.

Como funcionam as Migrations?

As Migrations servem para controlar as mudanças feitas no banco de dados.

Sempre que adicionamos ou alteramos alguma propriedade nas Models, podemos criar uma Migration para registrar essa mudança.

Depois, ao executar o comando:

dotnet ef database update

o Entity Framework verifica o que mudou e atualiza o banco automaticamente.

Para saber quais alterações já foram aplicadas, ele utiliza uma tabela chamada __EFMigrationsHistory.

Essa tabela guarda o histórico das Migrations executadas.

⸻

3. SQLite

O SQLite foi o banco de dados utilizado no projeto.

Uma das coisas que achei interessante é que ele funciona através de um único arquivo, sem precisar instalar ou configurar um servidor de banco de dados.

Isso torna a utilização muito simples para projetos acadêmicos e ambientes de teste.

Vantagens do SQLite

As principais vantagens são:

* Fácil instalação;
* Não precisa de servidor;
* Baixo consumo de recursos;
* Fácil transporte entre computadores;
* Ótimo para aprendizado e desenvolvimento.

Limitações do SQLite

Apesar das vantagens, ele possui algumas limitações.

A principal delas está relacionada à concorrência.

Como tudo fica armazenado em um único arquivo, quando muitas pessoas tentam gravar dados ao mesmo tempo podem ocorrer bloqueios e redução de desempenho.

Para aplicações pequenas isso não costuma ser um problema, mas em sistemas maiores pode causar dificuldades.

Quando migrar para PostgreSQL ou SQL Server?

A migração deve acontecer quando o sistema começar a crescer e receber muitos acessos simultâneos.

Bancos como PostgreSQL e SQL Server foram desenvolvidos para suportar grandes quantidades de usuários, dados e operações ao mesmo tempo.

Por isso, são mais indicados para ambientes corporativos e aplicações em produção.

⸻

Conclusão

Com essa pesquisa foi possível entender melhor como funcionam as tecnologias utilizadas no Sistema Biblioteca.

A Injeção de Dependência ajuda a organizar o código e reduzir o acoplamento entre as classes. O Entity Framework Core facilita o acesso ao banco de dados através do ORM e das Migrations. Já o SQLite é uma excelente opção para estudos e desenvolvimento, porém possui limitações quando o sistema cresce e passa a ter muitos usuários simultâneos.

Esses conceitos são importantes para compreender não apenas como o sistema funciona, mas também como ele pode evoluir futuramente.