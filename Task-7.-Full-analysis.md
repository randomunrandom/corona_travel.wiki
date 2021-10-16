# Product description
Our goal is to allow users to travel online from home via any device of their liking. They'll start by opening an app or a link and choosing a desired destination. After choosing a location, users can choose to view destination in 3D, look at some 3D photos or videos or learn some facts about the place.

# Personas
* Lena

<img src="https://github.com/randomunrandom/corona_travel/blob/f1f58be67e913d61fe372e9691ec23e369d3d59c/persona%20Elena.jpg" width="20%" alt="Picture of Lena" />

21 y. o.

Software engineer student

work as C++ developer

Lena wants to go to Spain but the country is closed

* Sergey

<img src="https://github.com/randomunrandom/corona_travel/blob/f1f58be67e913d61fe372e9691ec23e369d3d59c/persona%20Sergey.jpg" width="40%" alt="Picture of Sergey" />

has 5 kids

does not have money to travel with family

has money to travel by himself but doesn't have anyone to watch after the kids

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

![story map](https://github.com/randomunrandom/corona_travel/blob/main/Task7/Story%20Map.png)

# Use case diagram
![use case](https://github.com/randomunrandom/corona_travel/blob/main/Task5/use%20case.png)

# Interaction analysis
![cards](https://github.com/randomunrandom/corona_travel/blob/main/Task6/Interaction%20analysis.JPG)

| Use case             | Cooperation name         | Used roles                                                     | Candidate classes  |
| ---------------------| -------------------------|----------------------------------------------------------------|--------------------|
| Choose Journey       | Choose and view Journey  | User - actor, Journey - provider                               | User, Journey      |
| Choose Journey       | View Place               | User - actor, Place - provider                                 | User, Place        |
| Move on 3D Map       | Moving on Place          | User - actor, Map - media provider, Place - storage            | User, Place, Map   |
| Read facts           | Showing facts            | User - actor, Fact - information, Place - storage              | User, Place, Fact  |
| Listen to the sounds | Playing sounds           | User - actor, Audio - info, Place - storage                    | User, Place, Audio |
| Have a quiz          | Solving quiz             | User - actor, Fact - information, Quiz - storing links between | User, Fact, Quiz   |
| View quiz results    | View results             | User - actor, System - storage and provider                    | User, System       |

# Final class diagram
![class diagram](https://github.com/randomunrandom/corona_travel/blob/main/Task6/Class%20Diagram.png)

# Detailed behaviour
![detailed behaviour](https://github.com/randomunrandom/corona_travel/blob/main/Task7/Activity%20diagram.png)