<img src="https://imgur.com/dmZSyhe.png" width="200px" alt="RPI TV Glimpse Logo" />

## What is Glimpse?

Glimpse is the codename for RPI TV's modern software infrastructure. It was conceptualized and started in late 2019 by Erik Roberts, with the ultimate goal of integrating all of RPI TV's custom software technologies into one large system.

## Glossary

This project is primarily maintained by Computer Science students at Rensselaer Polytechnic Institute, and as a result, most of this wiki is designed to be digestible by a first- or second-year Computer Science student. While reading through this wiki, you may come across words, technologies, paradigms, etc. which you have never heard of before. Additionally, this project introduces some custom "lingo". This glossary will hopefully assist you in understanding what is meant in those situations.

#### GraphQL
An alternative to REST APIs that allows clients to specify what data they want. GraphQL can be more complex to implement but saves bandwidth due to not sending large amounts of unused data. GraphQL also has built-in data streaming support (via Subscriptions), so you don't need to have your own Web Socket implementation for real-time data.

#### JSON
Stands for ["JavaScript Object Notation"](https://en.wikipedia.org/wiki/JSON). JSON serves as a way to serialize objects within your application into a text format, which can be parsed back into the original object. JSON is often used to send data through a REST API. Some database columns in the Glimpse API also store their data in a JSON format.

> ℹ️ Functions on an object cannot be serialized into JSON. Additionally, A serialized object created by a class will not include any data about what class the object was created from.

#### Container
A controlled environment for applications to run in, completely separating resources from the main operating system. This allows you to operate server applications without fear that one application will be able to interfere with other applications or services running on the computer, and helps alleviate the ["it works on my machine"](https://www.reddit.com/r/ProgrammerHumor/comments/70we66/it_works_on_my_machine/) issue.

#### Docker
A tool for creating and managing containers and container images.

#### Express.js
An unopinionated Node.js framework for setting up HTTP servers. Nest.js is built on top of Express.js.

#### Foreign Key
A connection between two rows in different tables within a database. For example, connecting a `user` column to the `id` column in a `users` table. The database will then require that a row with the corresponding ID exists.

#### Index (Database)
A lookup-table for finding data within a database much faster, like the index found below.

#### NestJS
A server-side Node.js framework that runs the core of the Glimpse API.

#### Node.js
A JavaScript runtime for running JavaScript applications on servers, instead of just for browsers. The entire Glimpse API is written in JavaScript and runs within the Node.js runtime.

#### NPM
A package manager for Node.js applications. Also allows us to setup scripts within our `package.json`.

#### NPX
A command-line tool to easily call CLI tools from NPM packages without having to manually download and install the package.

#### PostgreSQL (Postgres)
The [RDBMS](https://en.wikipedia.org/wiki/Relational_database) used by Glimpse to store data in our database.

#### Primary Key (Database)
Unique identifier for a row. No two rows in the same table can have the same value in the primary key column. Value also cannot be null.

#### Prisma Client
A JavaScript [ORM](https://en.wikipedia.org/wiki/Object%E2%80%93relational_mapping) that lets us easily interact with the database without having to write our own SQL statements.

#### Prisma Migrate
A command-line tool that serves as version control for the database, which allows you to easily deploy database schema changes.

#### REST
Stands for ["Representational State Transfer"](https://en.wikipedia.org/wiki/Representational_state_transfer). In general, REST APIs are likely what you think of when you think of a web API: You send a request to a URL and the server responds with data (usually in the form of JSON).


