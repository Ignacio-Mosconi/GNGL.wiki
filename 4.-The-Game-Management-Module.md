## **Functionality**

It contains basic features commonly present in every game, gameplay-wise. The idea is that if something has more to do with the mechanics of the game rather than the technical aspect of it, it will most likely be found inside this module. At the moment, this section only provides functions, classes and structures that give you the ability to create your own **leaderboards** for your game. Basically, you will be able to store **score registers** that consist of the name of the player and the score itself. These are automatically inserted in the right position inside the leaderboard you make once you add them, so that they are sorted according to the score related to them. That way, you will be able to keep a record of the best players for that arcade-like title you are working on. You can set a limit for the leaderboards, as well as retrieve a specific score from the ranking. Whenever you insert a new high score, if insering it would increase the size you had previously set for the leaderboard, it will automatically get rid of the lowest score from the record. The module is still in progress, so be mindful if you find any errors while you use it.

## **Functions**

* `gn::createScore(string name, int score)`

Creates a _**scoreReg**,_ and fills it with the arguments passed in. It doesn't require to be destroyed with any function when you don't need it anymore.

* `gn::createLeaderboard(int size = DEFAULT_SIZE)`

Creates a pointer to a new leaderboard, and limits its size to the value passed in; if no value is provided, then it will default to a top ten ranking.  
**WARNING:** you should call _**"gn::destroyLeaderboard"**_ whenever you want to get rid of the leaderboard.

* `gn::destroyLeaderboard()`

Frees the memory assigned to the leaderboard; call this only when you don't require the leaderboard anymore.

## **Structures**

* `gn::scoreReg`

This structure stores the name of a player (as a string), as well as their score (as an integer).

## **Classes**

* `gn::Leaderboard`
 
It's a class that represents... well, a leaderboard. It should be initialized as a pointer using the _**"gn::createLeaderboard"**_ function, and should be properly dispossed of with _**"gn::destroyLeaderboard"**_.

### Methods

* `bool addScore(const scoreReg& score)`  
Automatically inserts a previously created _**scoreReg**_ inside the leaderboard in the correct position (isn't it great?). The method returns whether the score was properly added to the list or not. If it fails, don't worry right away: it could mean that your leaderboard is full, and the new score isn't higher that the one from the last of the top players.

* `bool clearLeaderboard()`  
Gets rid of all of the records inside the leaderboard, but you can still use it to add new scores. Use this carefully, though. It returns if it was possible to make the operation.

* `bool resizeLeaderboard(const int& newSize)`  
Sets a new limit to the maximum number of _**scoreRegs**_ that the leaderboard holds. If the new size is higher than the previous size, it will leave the ranking intact; but if the new size is lower, then it will get rid of the worst scores of the register. Like the previous methods, it returns whether the operation was succesful or not.

* `scoreReg getTopScore() const`  
Returns the best _**scoreReg**_ from the leaderboard.  
**WARNING:** call this only if you know that the leaderboard isn't empty, as there is no error handling for the method yet.

* `string getBestPlayer() const`  
Returns the name of the best player (without its score value) as a string.  
**WARNING:** call this only if you know that the leaderboard isn't empty, as there is no error handling for the method yet.

* `int getBestScore() const`  
Returns only the score of the best player in the leaderboard, unlike _**"getTopScore"**_, which provides the whole register. Useful for quick comparisons between numerical scores.  
**WARNING:** call this only if you know that the leaderboard isn't empty, as there is no error handling for the method yet.

* `scoreReg retrieveScore(const int& ranking) const`  
Returns the complete register (name and proper score) of the person ranked at the position passed in. Note that there is no difference between calling this and calling _**"getTopScore"**_ when you provide a ranking of "1".  
**WARNING:** call this only if you know that the leaderboard isn't empty, as there is no error handling for the method yet.

* `int getCurrentSize() const`  
Simply provides the size of the leaderboard, in case you don't remember it. Useful to navigate through all of the scores and stop at the right place.