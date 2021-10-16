# Product description
Our goal in to allow **users** to travel online from home via any device of their liking. They'll start by opening an app or a link and choosing a desired **destination**. After choosing a location, **users** can choose to view **destination** in 3D, look at some **3D photos** or **videos** or learn some **facts** about the **place**.

# Story map
As Sergey
* I want to travel abroad, observe nature and visit new places
So that I will gain a new experience and will not spend much time and money
* I want to choose the **destination** and go to explore new sights
So that I will be surrounded by nice landscapes
* I want to listen to nice **sounds** and enjoy waterfalls
So that I can relax after work

As a result I have relaxed and start loving my children again

As Lena 
* I want to relax after my work and studying
So that I will be recharged for the next day
* I want to move to another country and get known with historical **facts** and have a fun time by solving **quiz**
So that I will gain knowledge and experience

As a result I have done it and enjoyed my life :) 
# Use case diagram
![use case](https://github.com/randomunrandom/corona_travel/blob/main/Task5/use%20case.png)

# Class candidates
Based on description and user story in [Task3](https://github.com/randomunrandom/corona_travel/blob/c0231f534defd03539edac0142a58a1222940785/Task%203.%20Product%20definition.pptx)

| Candidate   | Criteria  | Stored information                                              | Operations                           |
|:------------|-----------|:----------------------------------------------------------------|:-------------------------------------|
| User        | SIOAT     | name, hash of a password, quiz results, visited places          | take a quiz, view places             |
| App         | SIOAUT    | version, device, user info                                      | login, RU map, CRUD place, CRUD quiz |
| Location    | duplicate | of                                                              | Place                                |
| Destination | duplicate | of                                                              | Place                                |
| 3-D media   | SOT       | name, author, metadata                                          | CRUD                                 |
| Fact        | SOT       | place, 3D-media(?), qestion4quiz, answers4quiz                  | CRUD                                 |
| Client      | duplicate | of                                                              | App                                  |
| Place       | SIOAUT    | location, list of facts, list of quizes, name, 3d-media, sounds | add, add fact, add media, add quiz   |
| Sound       | SOT       | name, duration, author                                          | CRUD                                 |

Included not from description or story, but as a logical counterpart to above

| Candidate   | Criteria  | Stored information                                 | Operations                                                       |
|:------------|-----------|:---------------------------------------------------|:-----------------------------------------------------------------|
| Server      | SIOAUT    | version, map, places, quizes                       | login, RU map, CRUD place, CRUD quiz, CRUD sound, CRUD 3d-media  |
| Map         | SIT       | list of places, lsit of journeys                   | add place, remove place, move to                                 |
| Journey     | SIOAU     | name, date started, list of places, list of quizes | create, add place, remove place, add quiz, remove quiz, postpone |
| Quiz        | SIOAUT    | list of facts, name, author                        | solve, create, add fact                                          |

# Domain model diagram
![class diagram](https://github.com/randomunrandom/corona_travel/blob/main/Task5/Class%20Diagram.png)
