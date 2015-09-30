# Locations 
Startklaar@Startklaar-pc /cygdrive/c/cygwin64/HP
$ cat azkabanscript.word_freq.csv azkabanbook.word_freq.csv | grep -E '(Hogwarts|Azkaban|Hogsmeade|Shrieking|Shack|Whomping|Willow)' | column -t
Azkaban    11
Hogsmeade  4
Hogwarts   13
Shack      3
Shrieking  3
Whomping   12
Willow     14
Azkaban    47
Hogsmeade  62
Hogwarts   92
Shack      10
Shrieking  10
Whomping   15
Willow     23

Startklaar@Startklaar-pc /cygdrive/c/cygwin64/HP
$ cat azkabanbook.word_freq.csv | grep -E '(Hogwarts|Azkaban|Hogsmeade|Shrieking|Shack|Whomping|Willow)' | column -t
Azkaban    47
Hogsmeade  62
Hogwarts   92
Shack      10
Shrieking  10
Whomping   15
Willow     23

Startklaar@Startklaar-pc /cygdrive/c/cygwin64/HP
$ cat azkabanbook.word_freq.csv | grep -E '(Hogwarts|Azkaban|Hogsmeade|Shrieking|Shack|Whomping|Willow)' | column -t > booklocations.csv

Startklaar@Startklaar-pc /cygdrive/c/cygwin64/HP
$ cat azkabanscript.word_freq.csv | grep -E '(Hogwarts|Azkaban|Hogsmeade|Shrieking|Shack|Whomping|Willow)' | column -t
Azkaban    11
Hogsmeade  4
Hogwarts   13
Shack      3
Shrieking  3
Whomping   12
Willow     14

Startklaar@Startklaar-pc /cygdrive/c/cygwin64/HP
$ cat azkabanscript.word_freq.csv | grep -E '(Hogwarts|Azkaban|Hogsmeade|Shrieking|Shack|Whomping|Willow)' | column -t > scriptlocations.csv

Startklaar@Startklaar-pc /cygdrive/c/cygwin64/HP
$ join booklocations.csv scriptlocations.csv| column -t
Azkaban    47  11
Hogsmeade  62  4
Hogwarts   92  13
Shack      10  3
Shrieking  10  3
Whomping   15  12
Willow     23  14
