Obvious elements in Stan's dialect:

1. gerund ending in "-in'" vs. "-ing";

2. omission of the 'h' in words beginning with an 'h';

3. pronunciation of 'th' as 'f(f)' or 'v';

4. contraction of word combinations like "'Choo" vs. "What did you" and "dincha" vs. "didn't you".

Script to find this kind of gerunds:

cat azkabanbook.txt | grep -o -w -E "\w+in'" | column -t > azkabanbook_dialect.csv

cat azkabanscript.txt | grep -o -w -E "\w+in'" > azkabanscript_dialect.csv