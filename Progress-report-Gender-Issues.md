One of the topics of choice to highlight is gender issues and if/how they occur within the script and the book. After close reading or deep reading the film script and the book it was clear that male (men, man, wizard, him, himself, his and he) and the female (woman, women, witch, her, hers and herself) words occurred. So distant reading was applied. By running scripts on these words and putting them together in a word count script in the command line, interesting things came forward that can be interpreted. The film script by itself consisted of a majority of male words. What caught the attention was that ‘he’ occurred 61 times and ‘she’ only 9. Even though there are two male main characters and only one female main character, so if gender would be equal that means that twice as much ‘he’s’ can occur, ’he’ is almost seven times as much present as ‘she’.

Instead of scrolling trough the whole frequency lists of the book and the filmscript, scripts will be made to be able to work faster and more efficient.

**'He' and 'She'**

Step 1.  
cat azkabanbook.txt | tr -sc '[A-Z][a-z]' '[\012*]' | sort | uniq -c | awk '{print $2 "\t" $1}' >     azkabanbook.word_freq.csv

cat azkabanscript.txt | tr -sc '[A-Z][a-z]' '[\012*]' | sort | uniq -c | awk '{print $2 "\t" $1}' > azkabanscript.word_freq.csv

cat azkabanscript.word_freq.csv azkabanbook.word_freq.csv | grep -E 'he|she' | column -t

Problem: Al the words that start with 'he' occurred.

Step 2.   
cat azkabanscript.word_freq.csv azkabanbook.word_freq.csv | grep -w -i -E 'She|He' | column -t outcome:   He 54  
She 10  
he 61  
she 9  
HE 14  
He 608  
SHE 4  
She 113  
he 1474  
she 251  
  
Problem: distinction between capital letters and lower case letters.

Step 3.   
Merging uppercase and lowercase for both the filmscript and the book:  

tr '[a-z]' '[A-Z]' < azkabanbook.word_freq.csv |
tr -sc '[A-Z]' '[\012*]' | sort | uniq -c
tr '[a-z]' '[A-Z]' < azkabanscript.word_freq.csv |
tr -sc '[A-Z]' '[\012*]' | sort | uniq -c 

outcome: no distinction between capitals and lower case letters anymore

Step 4.   
cat azkabanscript.word_freq.csv azkabanbook.word_freq.csv | grep -w -i -E 'She|He' | column -t Outcome/problem: the same content as during step 2 occurred

Step 5.   
to solve the problem that occurred during step 4.

Step 6.  
Run different gender related words and see what comes out.

- Witch and Wizard
- Woman/Women and Man/Men

Step 7.   
Interpretation

- It is striking to notice that one of the most populair stories world wide has such gender issues hidden.

Step 8.   
Answering the research question my means of gender issues