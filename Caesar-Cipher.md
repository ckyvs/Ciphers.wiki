This is the first cipher anyone will learn in a traditional cryptography class and, coincidentally, the first one here!!

This is just a straight forward implementation of reading a string, taking a key, and shifting it accordingly.

**The following points explain the basic functionality and workarounds used to overcome certain problems**

* The getdat function reads the input and returns the length of the string read. 

* getchar() function has been used to clear stdin cache.

  ( https://www.go4expert.com/articles/solution-using-scanf-fgets-c-t27148/ This post explains the problem and the workaround used )

* Now, to shift the letters, ASCII values of letters are used and a ternary operator has been used to select ASCII values of only lower-case letters. If the letters skip the first or last letters, an `if` condition is used to cycle back to respective opposite end.

* Finally, the strings are manually null-terminated to prevent extra characters from creeping in.
