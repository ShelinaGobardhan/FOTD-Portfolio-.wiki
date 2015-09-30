Research question: 
>How do movies adapted from books differ from the book itself? 

Explanation of our research question: 
>Nowadays lots of people prefer going to the movies instead of reading a book. However, a lot of movies are adaptations of literary works and other books. But how much of the original work can be seen in the film? Can the experience of a watcher compare to the experience of the reader? Results of the investigation can help shed light on how much of the original work is lost in a movie adaptation. One could get insight in whether a watcher of a movie is able to get the same experience from the movie as the author of the book intended for the reader. 

Approach:
>In our approach we make use of “Unix for Poets” by Kenneth Ward Church. 
We are working with two data sets. The first data set contains a digital version of the book “Harry Potter and the prisoner of Azkaban”, the second data set contains a digitized version of the movie script of the book’s movie adaptation. 
Firstly a standardized version of each data set was created by using the following commands: 

    cat FILE1 
    wc -l FILE1 
    wc -m FILE1
    tr -d [:punct:] < FILE1 > FILE2
    tr [:upper:] [:lower:] < FILE2 > FILE3
    tr -d '\r' < FILE3 > FILE4
    tr ' ' '\n' < FILE4 > FILE5
    sort FILE5 > FILE6
    uniq -c FILE6 > FILE7

After this a frequency list of both data sets could be made by using the command:

    sdiff azkabanbook-wordfreq.txt azkabanscript-wordfreq.txt > wordfreqdif.txt
    cat wordfreqdif.txt 

However zooming in on the data the focus in this case lies in finding out whether the appearance of characters in the book concurred with the appearance on screen. For example, if in the book the person on which is focused most is Harry, after that Ron and the least focus was on Hagrid, does this then mean that the same is the case in the movie? Or does perhaps Dumbledore get the least screentime? In order to find the answer to this question the appearcance of the names of the different characters in both the book and the movie script will be compared in order to come to a conclusion.  

With the current data sets the following command was used to test whether the desired output was given: 

    grep -E 'harry|hogwarts|voldemort' azkabanbook-wordfreq.txt azkabanscript-wordfreq.txt

    azkabanbook-wordfreq.txt:      9        harry
    azkabanbook-wordfreq.txt:      2        harrys
    azkabanbook-wordfreq.txt:      1 boggartvoldemort
    azkabanbook-wordfreq.txt:   1852 harry
    azkabanbook-wordfreq.txt:    178 harrys
    azkabanbook-wordfreq.txt:     92 hogwarts
    azkabanbook-wordfreq.txt:     37 voldemort
    azkabanbook-wordfreq.txt:     10 voldemorts
    azkabanscript-wordfreq.txt:    690 harry
    azkabanscript-wordfreq.txt:      2 harryhermioneron
    azkabanscript-wordfreq.txt:     81 harrys
    azkabanscript-wordfreq.txt:     32 hogwarts
    azkabanscript-wordfreq.txt:      1 skyhogwarts
    azkabanscript-wordfreq.txt:      6 voldemort

The script did not give the desired output, so another script was used with the original data sets: 

    cat azkabanbook.txt | tr -sc '[A-Z][a-z]' '[\012*]' | sort | uniq -c | awk '{print $2 "\t" $1}' >     azkabanbook.word_freq.csv

    cat azkabanscript.txt | tr -sc '[A-Z][a-z]' '[\012*]' | sort | uniq -c | awk '{print $2 "\t" $1}' > azkabanscript.word_freq.csv

    cat azkabanscript.word_freq.csv azkabanbook.word_freq.csv | grep -E 'Hogwarts|Harry|Voldemort' | column -t
    
    Harry      543    
    Hogwarts   13     
    Voldemort  6      
    Harry      2034
    Hogwarts   92
    Voldemort  48

 
This was closer to the desired output 

Analysis & Interpretation results: 
>

Reflection: (may include visulaisations results)
> 