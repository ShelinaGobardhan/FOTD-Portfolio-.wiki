Heb inmiddels soorten dialect-occurrences in kaart gebracht, en nu op basis van telling van eerste dialect-occurrences hypothese dat daarvan minder in script terecht is gekomen dan je zou mogen verwachten gezien de algemene indikking naar een kwart van het boek, en de indikking van dialectsprekers naar een derde vergeleken met het boek.

WC -W BOOK 108052, SCRIPT 25946 -> 24% INGEDIKT

STAN BOOK CA. 55, SCRIPT 18 -> 33%

HAGRID BOOK 265, SCRIPT 94 -> 36%

A. Obvious elements of Stan Shunpike's dialect:

1. gerund ending in "-in'" vs. "-ing";

2. omission of the 'h' in words beginning with an 'h';

3. pronunciation of 'th' as 'f(f)' or 'v';

4. contraction of word combinations like "'Choo" vs. "What did you" and "dincha" vs. "didn't you".


B. Obvious elements of Rubeus Hagrid's dialect:

1. gerund ending in "-in'" vs. "-ing";

2. "ter" vs. "to";




Scripts to find and count this elements of dialect:

1. Gerunds:

cat azkabanbook.txt | grep -o -w -E "\w+in'" > azkabanbook_dialect_gerund.csv #prints a list of only (-o) whole words (-w) ending in "-in'"

cat azkabanscript.txt | grep -o -w -E "\w+in'" > azkabanscript_dialect_gerund.csv #prints a list of only (-o) whole words (-w) ending in "-in'"

COUNT

68
7
10%

4356
701
16%

2. "ter" vs. "to":

cat azkabanbook.txt | grep -o -w -E "ter" > azkabanbook_dialect_to.csv #prints a list of all occurrences of the word "ter" in book

wc -l azkabanbook_dialect_to.csv #counts all occurrences of the word "ter" in book

50 azkabanbook_dialect_to.csv #number of "ter" in book

cat azkabanscript.txt | grep -o -w -E "ter" > azkabanscript_dialect_to.csv
wc -l azkabanscript_dialect_to.csv

9 azkabanscript_dialect_to.csv #number of "ter" in script

cat azkabanbook.txt | grep -o -w -E "to" > azkabanbook_standard_to.csv
wc -l azkabanbook_standard_to.csv

2579 azkabanbook_standard_to.csv #number of "to" in book

cat azkabanscript.txt | grep -o -w -E "to" > azkabanscript_standard_to.csv
wc -l azkabanscript_standard_to.csv

461 azkabanscript_standard_to.csv #number of "to" in script

BOTH 18%

3. 

...

TO BE CONTINUED!