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

cat azkabanbook.txt | grep -o -w -E "\w+in'" > azkabanbook_dialect_gerund.csv #prints only (-o) whole words (-w) ending in "-in'"

cat azkabanscript.txt | grep -o -w -E "\w+in'" > azkabanscript_dialect_gerund.csv #prints only (-o) whole words (-w) ending in "-in'"

2. "ter" vs. "to":

cat azkabanbook.txt | grep -o -w -E "ter" > azkabanbook_dialect_to.csv #prints all occurrences of the word "ter"

cat azkabanbook.txt | grep -o -w -E "to" > azkabanbook_standard_to.csv #prints all occurrences of the word "to"

3. 

...

TO BE CONTINUED!