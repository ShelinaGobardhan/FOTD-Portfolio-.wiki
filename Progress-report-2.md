This project started with creating frequency lists of all the words in the book and in the movie script. We used this code:

    grep -E 'harry|hogwarts|voldemort' azkabanbook-wordfreq.txt azkabanscript-wordfreq.txt 

    sdiff azkabanbook-wordfreq.txt azkabanscript-wordfreq.txt > wordfreqdif.txt

    cat wordfreqdif.txt

These lists are visible under the 'home' directory. 
We have to pay attention to the fact that in the movie script the names of the characters that are speaking are announced with a ':', for example Harry: “bla, bla”.  That is why we created two movie scripts. One with the stagenames and one without. 

