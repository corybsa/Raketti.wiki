The project is split up into 3 different solutions: one for client side code, one for server side code, and one for code that is shared between client and server.

## Raketti.Client
The client solution is where all the client side code lives. This is where pages, routing, services, and everything front-end is created. [Learn more here](https://github.com/corybsa/Raketti/wiki/Raketti.Client).

## Raketti.Server
The server solution is where all the server side code lives. This is where data is retrieved from the database, processed, and sent back to the client. [Learn more here](https://github.com/corybsa/Raketti/wiki/Raketti.Server)

## Raketti.Shared
This is where code that is shared between client and server lives. An example of shared code is data models. A data model is a C# representation of the data returned by a SQL query/stored procedure.