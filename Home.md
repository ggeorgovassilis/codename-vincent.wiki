Welcome to the codename-vincent wiki!

So far this is just a notepad for random thoughts - structure will follow later.

# Functional scope

codename-vindent is a task automation application. You create tickets which are then executed by bots. You can track each ticket's status over a web GUI.


# Architecture

The application is wired together from a bunch of other applications using Docker. The UI is a web ticketing system (something like bugzilla) where users create tickets. A workflow engine (TBD) then splits these tickets into smaller, more technical tickets which are then executed by bots (cron jobs/ansible/TBD). Bots read any configuration information they need from the ticket and write back into it any logs/errors. User management is done either through the ticketing system or a (TBD) user repository. HTTP requests are channelled through an entry API gateway (TBD). Configuration is tracked in some source code repository.

> 
>   +-------------+           +-----------------+      +-------------+
>   |             |           |                 |      |             |
>   | API gateway | --------- |    Ticketing    |------| User repo   |
>   |             |           |                 |      |             |
>   +-------------+           +-----------------+      +-------------+
>                                      |
>                                      |
>                             +-----------------+      +-------------+
>                             |                 |      |             |
>                             | Task execution  |------| Config repo |
>                             |                 |      |             |
>                             +-----------------+      +-------------+
>                                      |           
>                                      |         
>                             +-----------------+      +-------------+
>                             |                 |      |             |
>                             |      Bots       |------| IT systems  |
>                             |                 |      |             |
>                             +-----------------+      +-------------+



# Contributing
We don't currently accept contributions, but copying and using the project is, of course, allowed within the limits of the APL 2.0.

# Licensing
This project is available under the APL 2.0.