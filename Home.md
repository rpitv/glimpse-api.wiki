<img src="https://imgur.com/dmZSyhe.png" width="200px" alt="RPI TV Glimpse Logo" />

## What is Glimpse?

Glimpse is the codename for RPI TV's modern software infrastructure. It was conceptualized and started in late 2019 by Erik Roberts, with the ultimate goal of integrating all of RPI TV's custom software technologies into one large system.

## Glossary

This project is primarily maintained by Computer Science students at Rensselaer Polytechnic Institute, and as a result, most of this wiki is designed to be digestible by a first- or second-year Computer Science student. While reading through this wiki, you may come across words, technologies, paradigms, etc. which you have never heard of before. Additionally, this project introduces some custom "lingo". This glossary will hopefully assist you in understanding what is meant in those situations.

#### NestJS
A server-side Node.js framework that runs the core of the Glimpse API.

#### REST
Stands for ["Representational State Transfer"](https://en.wikipedia.org/wiki/Representational_state_transfer). In general, REST APIs are likely what you think of when you think of a web API: You send a request to a URL and the server responds with data (usually in the form of JSON).


#### JSON
Stands for ["JavaScript Object Notation"](https://en.wikipedia.org/wiki/JSON). JSON serves as a way to serialize objects within your application into a text format, which can be parsed back into the original object. JSON is often used to send data through a REST API. Some database columns in the Glimpse API also store their data in a JSON format.

> ℹ️ Functions on an object cannot be serialized into JSON. Additionally, A serialized object created by a class will not include any data about what class the object was created from.

#### GraphQL
An alternative to REST APIs that allows clients to specify what data they want. GraphQL can be more complex to implement but saves bandwidth due to not sending large amounts of unused data. GraphQL also has built-in data streaming support (via Subscriptions), so you don't need to have your own Web Socket implementation for real-time data.

