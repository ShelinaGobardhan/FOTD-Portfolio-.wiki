##  Locations

The last element to be compared was ‘locations’. Five important locations were chosen: Azkaban, Hogsmeade, Hogwarts, Shrieking Shack and Whomping Willow. In running the code there occurred no big problems, except one complication. Two of the locations consisted of two words, namely Shrieking Shack and Whomping Willow. It wasn’t possible to get this words resulted next to each other, because the words frequency list order the words under neat each other. 

Startklaar@Startklaar-pc /cygdrive/c/cygwin64/HP
$ cat azkabanbook.txt | tr -sc '[A-Z][a-z]' '[\012*]' | sort | uniq -c | awk '{print $2 "\t" $1}' > azkabanbook.word_freq.csv

Startklaar@Startklaar-pc /cygdrive/c/cygwin64/HP
$ cat azkabanscript.txt | tr -sc '[A-Z][a-z]' '[\012*]' | sort | uniq -c | awk '{print $2 "\t" $1}' > azkabanscript.word_freq.csv

$ join booklocations.csv scriptlocations.csv| column -t

Azkaban    47   11

Hogsmeade  62   4

Hogwarts   92   13

Shack      10   3

Shrieking  10   3

Whomping   15   12

Willow     23  14

Shrieking and Shack are both equally represented in the book and the script. Whomping and Willow are not, but after some close reading ‘willow’ is more mentioned, simply because they are talking about a willow or the book describes a location with the word willow. That’s why the results of the last two locations are interpreted only from the first words:

Shrieking Shack      10  3

Whomping Willow      15 12  

With the interpretation of all the locations we were wondering what this could tell us about the balance between the chapters in the book and the scenes in the movie. The interpretation is that the locations appear many more times in the book then in the script.  Only we forgot one practical issue. Of course the locations are less mentioned in the script, because the movie shows  the images of the locations and the writer has to describe it with words. In order to answer the main question: ‘How do movies adapted from books differ from the book itself?’ A more closer look at the text for a qualitative analysis is necessary. 
