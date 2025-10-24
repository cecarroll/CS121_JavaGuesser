# CS121_JavaGuesser

Inside main
Construct a GuesserGame


Constructer guessergame
correctguess initialize
gamemode initialize
keepGoing intitialize is true
turns is 0 

print via tha guesser game object if user wants to have a robot or human player
assign gamemode is playerinput

if guessergame gamemode = 1 
    call human game method
else if guessergame gamemode is 2
    call computer game method
else if guessergame gamemode is 0 
    print good bye
    deconstruct guessergame 
else 
    print try again silly human 



--for human game method 
set correctguess to randyjohnson 

while keepgoing  true 
    ask their guess
    if too high
        print too high 
    else if too low 
        print too low
    else 
        call gameover
        keepGoing false
    turns is turns plus 1 
    print turns consumed is turns 

if guessergame gamemode = 2 initialize a computer game / set gamemode to 2
call method computergame
print player pick a number but keep it secret!!
computerguess initialize equals 50
computerlowerbound initialize 0
computerupperbound initialize 100
while keepGoing is true
    print computer guesses computerguess
    ask player if guess is too high, low, or correct
    set to playerinput
    if playerinput is H
        print computer's guess too high ... recalculating ...
        set computerlowerbound to computerguess
    else if playerinput is L
        print computer's guess too low ... recalculating ... 
        set computerupperbound to computerguess
    else if player input is C
        call game over 
        (keepGoing is false)
    else 
        not a valid input. try again, silly human
    computerguess is lowerbound plus (upperbound - lowerbound) / 2 
    turns is turns plus one
    print turns consumed is turns 


