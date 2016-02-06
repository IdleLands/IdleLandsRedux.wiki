The project has a number of distinctions. The main ones are: The frontend, the webserver, the core and the database. To connect these clusters and make them communicate with as little problems as possible as well as improve code reuse, there are a couple of concepts that we'll handle in the Misc section. Most of these are mapped almost 1-to-1 with the solution/project structure in the repository.

## Frontend

** TODO **

## Webserver

This is where all the clients connect to. It creates a clean separation between the clients and the core server platform. Basically, translating user commands to changes in the system and translating system output to client-parsable messages.

For example, a client logs in on a webserver, the webserver checks with the database if the credentials are correct, if so, adds the user to the active user pool. Or for example, a battle has just finished and the battle task sends the battle log to each user in the battle. The webserver gets the message from the battle task and grabs the correct ip/client to send to.

In the future, there can be multiple webservers so that the bandwidth can be load-balanced.

## Core

The core is a very simple barebones executable, awaiting deployment of tasks. It's an executable that runs on a machine. The webserver deploys the first couple of tasks onto a core, such as the active users pool, which then insures further deployment of tasks over the available nodes.

### GameLogic

The gamelogic is the collection of tasks that can be deployed. Tasks like battles, moving on a map, keeping track of when a user needs to be pinged, etc.

### GameLogic DataEntities

The DataEntities are an extension of the [POCO's](http://stackoverflow.com/questions/2672409/what-is-entity-framework-with-poco) of the DataAccess project. That means that the extended POCO's get extended with attributes which are not required to store in the database, but make state management much easier in the gamelogic.

### Javascript interop

The GameLogic is heavily dependent upon scriptable javascript. That means that there has to be sufficient means for interoperability between javascript and the C# gamelogic. The current choice of library to do this is [Jint](https://github.com/sebastienros/jint) since it is the easiest to start with. But the performance is known to be less than the V8 engine, which means it might be switched out to V8 in the future.

## Database

The Database of choice right now is [PostgreSQL](www.postgresql.org). Although PostgreSQL supports schema-less (or rather, dynamic schema) Databases, we've opted for an explicit schema approach with normal SQL. 

As for accessing the Database, the project uses (NHibernate)[http://nhibernate.info/] with [FluentNhibernate](http://www.fluentnhibernate.org/) to easily define the schema.

## Misc
### Data contracts

For communicating between nodes and other nodes, as well as communicating between the webserver and the clients, the project defines a number of data contracts. These contracts not only define the structure of a message (like, contains a username and a password) but also a schema (like, username has a minimum length of 4 and password an exact length of 128). These constraints help protect against faulty data as well as a partial protection against garbage data.

### Common library

Some code is used throughout the entire project. When it is, it is put into the common library and maintained as a public 3rd party library with a proper API.