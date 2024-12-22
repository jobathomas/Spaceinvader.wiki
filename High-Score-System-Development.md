* In the first iteration of the high score system, the idea was to create a list, add the spaceship score to the list and render the max of that list to the screen surface (in the menu function) 
* However, with each restart, this list will continue growing in size infinitely, taking up memory. 


* A more efficient system is to create a high_score variable
* Make high score initally equal 0 
* If the spaceship score is greater than the high score, then set the high score to equal the spaceship score
* There is no need for a list. 