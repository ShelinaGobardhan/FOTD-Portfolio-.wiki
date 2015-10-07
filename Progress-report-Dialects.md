Some characters talk in a certain dialect, like Rubeus Hagrid and Stan Shunpike (the conductor of the Knight bus), but how is this portrayed in the book and the movie (script)?

**Chosen elements of dialect:**

A. Obvious elements of Stan Shunpike's dialect:
1. gerunds and words like “something” ending in "-in'" vs. "-ing";
2. omission of the 'd' in “and”;
3. omission of the 'h' in words beginning with an 'h';
4. pronunciation of 'th' as 'f(f)' or 'v';
5. contraction of word combinations like "'Choo" vs. "What did you" and "dincha" vs. "didn't you".

B. Obvious elements of Rubeus Hagrid's dialect:
1. gerunds and words like “something”  ending in "-in'" vs. "-ing";
2. omission of the 'd' in words like “and”;
3. "ter" vs. "to";
4. “yeh” vs. “you;
5. omission of the 't' in words ending with a 't'.

We have chosen the elements with the highest frequency, for statistical reasons. These are:
– -in';
– an';
– ter;
– yeh.

**Command line code for -in':**

cat azkabanbook.txt | grep -o -w -E "\w+in'" > azkabanbook_dialect_gerund.csv #prints a list of only (-o) whole words (-w) ending in "-in'"
wc -l azkabanbook_dialect_gerund.csv #counts all occurrences of words ending in "-in'" in book

cat azkabanscript.txt | grep -o -w -E "\w+in'" > azkabanscript_dialect_gerund.csv #prints a list of only (-o) whole words (-w) ending in "-in'"
wc -l  azkabanscript_dialect_gerund.csv  #counts all occurrences of words ending in "-in'" in script

cat azkabanbook.txt | grep -o -w -E "\w+ing" > azkabanbook_standard_gerund.csv #prints a list of only (-o) whole words (-w) ending in "-ing"
wc -l  azkabanbook_standard_gerund.csv #counts all occurrences of words ending in "-ing" in book

cat azkabanscript.txt | grep -o -w -E "\w+ing" > azkabanscript_standard_gerund.csv #prints a list of only (-o) whole words (-w) ending in "-ing"
wc -l azkabanscript_standard_gerund.csv #counts all occurrences of words ending in "-ing" in script

**Command line code for an':**

cat azkabanbook.txt | grep -o -w -i -E "an'" > azkabanbook_dialect_iand.csv #prints a list of all occurrences of the word "an'" in book ignoring case
wc -l azkabanbook_dialect_iand.csv #counts all occurrences of the word "an'" in book ignoring case

cat azkabanscript.txt | grep -o -w -i -E "an'" > azkabanscript_dialect_iand.csv #prints a list of all occurrences of the word "an'" in script ignoring case
wc -l azkabanscript_dialect_iand.csv #counts all occurrences of the word "an'" in script ignoring case

cat azkabanbook.txt | grep -o -w -i -E "and" > azkabanbook_standard_iand.csv #prints a list of all occurrences of the word "and" in book ignoring case
wc -l azkabanbook_standard_iand.csv #counts all occurrences of the word "and" in book ignoring case

cat azkabanscript.txt | grep -o -w -i -E "and" > azkabanscript_standard_iand.csv #prints a list of all occurrences of the word "and" in script ignoring case
wc -l azkabanscript_standard_iand.csv #counts all occurrences of the word "and" in script ignoring case

**Command line code for ter:**

cat azkabanbook.txt | grep -o -w -i -E "ter" > azkabanbook_dialect_ito.csv
wc -l azkabanbook_dialect_ito.csv

cat azkabanscript.txt | grep -o -w -i -E "ter" > azkabanscript_dialect_ito.csv
wc -l azkabanscript_dialect_ito.csv

cat azkabanbook.txt | grep -o -w -i -E "to" > azkabanbook_standard_ito.csv
wc -l azkabanbook_standard_ito.csv

cat azkabanscript.txt | grep -o -w -i -E "to" > azkabanscript_standard_ito.csv
wc -l azkabanscript_standard_ito.csv

**Command line code for yeh:**

cat azkabanbook.txt | grep -o -w -i -E "yeh" > azkabanbook_dialect_iyou.csv
wc -l azkabanbook_dialect_iyou.csv

cat azkabanscript.txt | grep -o -w -i -E "yeh" > azkabanscript_dialect_iyou.csv
wc -l azkabanscript_dialect_iyou.csv

cat azkabanbook.txt | grep -o -w -i -E "you" > azkabanbook_standard_iyou.csv
wc -l azkabanbook_standard_iyou.csv

cat azkabanscript.txt | grep -o -w -i -E "you" > azkabanscript_standard_iyou.csv
wc -l azkabanscript_standard_iyou.csv

**Results:**

Character(s)Book number
Script number
Book -> script % 
in'
Stan and Hagrid
68
7
10%
ing

4356
701
16%
ter
Hagrid
50
9
18%
to

2603
493
19%
yeh
Hagrid
59
25
42%
you

1425
370
26%
an'
Stan and Hagrid
52
11
21%
and

2677
465
17%


**Conclusion:**

With the command wc -w I have counted the number of all words in the book, in the script, and in the script without stagenames: book 108052 words, script 25946, script2 9808. This means that the number of words has decreased to 24% (script) – 10% (script2).
In our subject 'Characters', the occurrences of Stan had decreased from book 52 to script2 7, which is 14%; the occurrences of Hagrid had decreased from book 265 to script2 53, which is 20%.
All percentages in the table with results are within this range of 'decreasing-percentages' from book to script, except the percentages of 'yeh' vs. 'you'. 'Yeh' is far more used in the script than one would expect. 
An explanation of this result could be, that it is a simple word to use by an actor to give an idea of speaking dialect.