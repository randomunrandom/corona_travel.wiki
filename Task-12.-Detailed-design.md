# Most important principles
* Simplicity
* Separation of concerns
* Don't Repeat Yourself (DRY)
* Easy to extend
* Weak bounds

# Design case 1
**Problem:** don’t read settings file multiple times because using file settings is slow
**Solution:** the class responsible for reading file with settings should be created only once and read file at creation. Use singleton
![](https://github.com/randomunrandom/corona_travel/blob/main/Task12/Singleton.png)

# Design case 2
**Problem:** get settings in routes as dependency to process routes asynchronously
**Solution:** use factory to create the same config for every route
![](https://github.com/randomunrandom/corona_travel/blob/main/Task12/Factory.png)

# Design case 3
**Problem:** range of similar actions (but not all) while working with different types of media. 
Similar actions: get address by id, download
Different actions: present (display or play), stop presenting
**Solution:** use template method
![](https://github.com/randomunrandom/corona_travel/blob/main/Task12/template%20method.png)

# Design case 4
**Problem:** several classes (quiz, 2D markers) use facts and need to be notified when a new fact is added by fact searcher
**Solution:** use observer
![](https://github.com/randomunrandom/corona_travel/blob/main/Task12/observer.png)