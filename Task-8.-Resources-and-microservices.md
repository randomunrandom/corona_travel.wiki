# Event storming
![Event storming](https://github.com/randomunrandom/corona_travel/blob/main/Task8/Event%20storming.png)

# Detailed class diagram
![class diagram](https://github.com/randomunrandom/corona_travel/blob/main/Task8/Class%20Diagram%20Finalo4ka.drawio.png)

# Service diagram (physical dfd)
![dfd](https://github.com/randomunrandom/corona_travel/blob/main/Task8/Physical%20DFD.drawio%20(2).png)

# Traceability
| Microservice  | Resource            | Domain classes                                    | Use case            |
|---------------|---------------------|---------------------------------------------------|---------------------|
| 2D map        | Place               | Map, 2D Marker                                    | Choose a place      |
| 3D map        | 3D Marker           | 3D Marker, Panorama, Media, Excursion, Fact, Quiz | Move in the 3D map  |
| Quiz manager  | Quiz, Signed User   | Quiz, Quiz manager, Signed User                   | Solve quiz          |
| Fact searcher | Search engine, Fact | Search engine, Fact, Administrator | Search facts | Search facts        |

# Excpected technologies
* ASGI
* NoSQL (Document oriented DB)
* Oauth 2.0
* Containerization
* CI/CD
* Orchestration

