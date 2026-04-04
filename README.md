# rock_paper_scissor
Odin project for rock paper scissor game 
Plan :

1. get rock/paper/scissor from the user 
2. get a random rock/paper/scissor from computer
3. dicide who the winner
4. add point to the winner 


Pseudocode :

1. get rock/paper/scissor from the user 
    a. Use prompt funtion to get user selection
    b. save it in a variable "userChoice"

2. get a random rock/paper/scissor from computer
    a. Use Math.random function to get value from 0-1
    b. allocate 0 - 0.33 as rock , 0.34 - 0.66 as paper and 0.67 - 1 as scissor
    c. save it in a variable "computerChoice"

3. Dicide the winner
    a. compare the userChoice and computerChoice
    b. IF userChoice is rock and computerChoice is paper
        computerChoice is winner
    c. IF userChoice is paper and computerChoice is scissor
        computerChoice is winner
    d. IF userChoice is scissor and computerChoice is rock
        computerChoice is winner
    e. IF userChoice is rock and computerChoice is scissor
        userChoice is winner
    f. IF userChoice is scissor and computerChoice is paper
        userChoice is winner
    g. IF userChoice is paper and computerChoice is rock
        userChoice is winner
    h. ELSE draw , next round

4. add point to the winner
    a. create a variable for points to user and computer and initialise to 0
    b. IF userChoice won add 1 to user
    c. IF computerChoice won add 1 to computer
    d. console.log( "User score : "points"  |  computer score : "points")