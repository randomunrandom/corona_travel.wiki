# Product description
Our goal is to allow users to travel online from home via any device of their liking. They'll start by opening an app or a link and choosing a desired destination. After choosing a location, users can choose to view destination in 3D, look at some 3D photos or videos or learn some facts about the place.

# Use case diagram
![use case](https://github.com/randomunrandom/corona_travel/blob/main/Task5/Use%20case_new%20version.png)

# System architecture
Most important principles within our architecture:
* Simplicity
* Separation of concerns
* Don't Repeat Yourself (DRY)
* Easy to extend
* Weak bounds

![dfd](https://github.com/randomunrandom/corona_travel/blob/main/Task8/Physical%20DFD.drawio%20(2).png)

# Solution stack
## Implementation
* API definition: OpenAPI
* Connection server for API: python uvicorn
* App framework: FastAPI (ASGI)
* Serialization/state format: json
* Database: MongoDB (NoSQL, Document-oriented)

## Testing tools
pytest

## Operations
* App initializer: none
* Code build  – No explicit build, project info with pyproject.toml
* CI/CD pipeline – GitHub Actions
* Delivery method  – Docker
* Monitoring – Grafana

# 2D Map servie
## Logical data model
![logic 2d map](https://github.com/randomunrandom/corona_travel/blob/main/Task11/DB_2DMAP.drawio.png)

## API summary
User Scenario 1: User opens 2D map to see places that he/she can visit, user selects a place on a map and start his/her experience
On a page map2D - GET /map/2D - get data for markers on 2D map, calls GET /place - (Choose destination)
On a page edit_map/2D - GET /place - get all of places that will be displayed on map
On a page edit_map/2D - POST /place - add data to 2D map
On a page edit_map/2D - PUT /place/{placeID} - modify marker on 2D map
On a page edit_map/2D - DELETE /place/{placeID} - remove marker from 2D map

# 3D Map Service
## Logical data model
![logic 3d map](https://github.com/randomunrandom/corona_travel/blob/main/Task11/DB_3DMAP.drawio.png)

## API summary
Scenario 2: User sees 3D Media, comes across some 3D markers with the info of a place, clicks on any point of the area. The map shows the views of the selected place in map.
On a page map3D - GET /map/3D - get data for markers on 3D map, calls GET /facts, GET /quizes and GET /media and filters out far away markers - (Move in the 3D map)
On a page map3D -GET /media/{media_id} - get media to display - (view 3D media of the place)
On a page map3D - GET /fact/{fact_id} -get fact to display - (see facts about sights)
On a page edit_map/3D - POST /facts - add a new fact
On a page edit_map/3D - PUT /fact/{fact_id} - update a fact by id

# Quiz manager service
## Logical data model
![quiz manager logic](https://github.com/randomunrandom/corona_travel/blob/main/Task11/DB_QuizManager.drawio.png)

## API summary
Scenario 5: User accepts the offer to have quiz. The system shows the list of questions for the quiz.

On a page quiz - GET /quiz - show available quizzes - (solve quizzes)
On a page /user/quiz - GET /user/{user_id}/quiz - show personal quizzes 
On a page /user/quiz - POST /user/{user_id}/quiz - create a new quiz
On a page /user/quiz - PUT /user/{user_id}/quiz - update a page
On a page /user/quiz - DELETE /user/{user_id}/quiz - remove personal quiz

# Fact Searcher service
## Logical data model
![fact searcher logical model](https://github.com/randomunrandom/corona_travel/blob/main/Task11/DB_Fact%20searcher.drawio.png)

## API summary
Scenario 7: Administrator decides to add new place to the app. He adds place to the database and in order to find facts for new place he requests fact searcher via API. Facts are saved in database with relevant attributes.
On a page fact_searcher - POST /factsearcher/new - get new facts
On a page fact_searcher - POST /factsearcher/checkbylocation - check that facts with the same location doesn’t exists
On a page fact_searcher - GET /facts - get list of facts to check for duplicates
On a page fact_searcher - POST /facts - add a new fact
On a page fact_searcher - GET /fact/{factID} - get info about the fact to check for duplicates

# Design cases
## Design case 1
Problem: don’t read settings file multiple times because using file settings is slow
Solution: the class responsible for reading file with settings should be created only once and read file at creation. Use singleton

![singleton](https://github.com/randomunrandom/corona_travel/blob/main/Task12/Singleton.png)

## Design case 2
Problem: get settings in routes as dependency to process routes asynchronously
Solution: use factory to create the same config for every route
![factory](https://github.com/randomunrandom/corona_travel/blob/main/Task12/Factory.png)

## Design case 3
Problem: range of similar actions (but not all) while working with different types of media. 
Similar actions: get address by id, download
Different actions: present (display or play), stop presenting
Solution: use template method
![template method](https://github.com/randomunrandom/corona_travel/blob/main/Task12/template%20method.png)

## Design case 4
Problem: several classes (quiz, 2D markers) use facts and need to be notified when a new fact is added by fact searcher
Solution: use observer
![observer](https://github.com/randomunrandom/corona_travel/blob/main/Task12/observer.png)

# Design complexity
## Chidamber-Kemerer suite (3D map service)
![complexity](https://github.com/randomunrandom/corona_travel/blob/main/Task13/Complexity.png)

## Service dependency metrics
![dependency metrics](https://github.com/randomunrandom/corona_travel/blob/main/Task13/Dependency%20metrics.png)


