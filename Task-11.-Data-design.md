# Logical data model
## Class diagram for 2D Map Service
![] (https://github.com/randomunrandom/corona_travel/blob/main/Task11/DB_2DMAP.drawio.png)

## Class diagram for 3D Map Service
![](https://github.com/randomunrandom/corona_travel/blob/main/Task11/DB_3DMAP.drawio.png)

## Class diagram for Quiz Manager
![](https://github.com/randomunrandom/corona_travel/blob/main/Task11/DB_QuizManager.drawio.png)

## Class diagram for Fact Searcher
![](https://github.com/randomunrandom/corona_travel/blob/main/Task11/DB_Fact%20searcher.drawio.png)

# API summary
## 2D Map
On a page map2D - GET /map/2D - get data for markers on 2D map, calls GET /place - (Choose destination)
On a page edit_map/2D - GET /place - get all of places that will be displayed on map
On a page edit_map/2D - POST /place - add data to 2D map
On a page edit_map/2D - PUT /place/{placeID} - modify marker on 2D map
On a page edit_map/2D - DELETE /place/{placeID} - remove marker from 2D map

## 3D Map
On a page map3D - GET /map/3D - get data for markers on 3D map, calls GET /facts, GET /quizes and GET /media and filters out far away markers - (Move in the 3D map)
On a page map3D -GET /media/{media_id} - get media to display - (view 3D media of the place)
On a page map3D - GET /fact/{fact_id} -get fact to display - (see facts about sights)
On a page edit_map/3D - POST /facts - add a new fact
On a page edit_map/3D - PUT /fact/{fact_id} - update a fact by id

## Quiz Manager
On a page quiz - GET /quiz - show available quizzes - (solve quizzes)
On a page /user/quiz - GET /user/{user_id}/quiz - show personal quizzes 
On a page /user/quiz - POST /user/{user_id}/quiz - create a new quiz
On a page /user/quiz - PUT /user/{user_id}/quiz - update a page
On a page /user/quiz - DELETE /user/{user_id}/quiz - remove personal quiz

## Fact searcher
On a page fact_searcher - POST /factsearcher/new - get new facts
On a page fact_searcher - POST /factsearcher/checkbylocation - check that facts with the same location doesn’t exists
On a page fact_searcher - GET /facts - get list of facts to check for duplicates
On a page fact_searcher - POST /facts - add a new fact
On a page fact_searcher - GET /fact/{factID} - get info about the fact to check for duplicates

# Physical schemas for Mongo DB
## Fact
```
{
description*	string
title: description
fact_id*	string
title: fact_id
pos*	Position{...}Jump to definition
 
}
```

## Place
```
{
place_id*	string
title: Place Id
name*	string
title: Name
pos*	Position{...}Jump to definition
display_on_2D_Map*	boolean
title: Display on 2D Map
 
}
```

## Quiz
```
{
quiz_id*	string($string)
name*	string($string)
questions_with_answer	[{
task*	string($string)
answers*	[{
option*	string
correct*	boolean
 
}]
 
}]
 
}
```

## Media
```
{
media_id*	string
title: Media Id
type*	string
title: Media Type
Enum:
[ photo, video, audio ]
name*	string
title: Name
pos*	Position{Jump to definition
lat*	number($float)
title: Lat
lng*	number($float)
title: Lng
 
}
 
}
```

# Query example for Mongo DB (facts)
```python
@app.post("/facts", tags=["resource:facts"])
    facts_collection.insert_one(fact.dict())

@app.get("/facts/{fact_id}", response_model=Fact, tags=["resource:facts"])
    fact = facts_collection.find_one({"fact_id": fact_id})

@app.patch("/facts/{fact_id}", response_model=Fact, tags=["resource:facts"])
    result = facts_collection.update_one({"fact_id": fact_id}, {"$set": new_fact_dict})

@app.put("/facts/{fact_id}", response_model=Fact, tags=["resource:facts"])
    result = facts_collection.replace_one(
        {"fact_id": fact_id},
        {"fact_id": fact_id, "name": fact.name, "description": fact.description, "pos": fact.pos.dict()},
    )

@app.delete("/fact/{fact_id}", tags=["resource:facts"])
    res = facts_collection.delete_one({"fact_id": fact_id})
```

# Team work
* Sofya Donskaya - 2D map service
* Danil Kireev - 3D map service
* Elena Karelina - Quiz manager service
* Artem Filimonov - Fact Searcher service
