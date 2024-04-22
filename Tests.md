# Regex

1. Lexical Analyzer - GetToken()

In the code, input.GetChar() gets the next character from standard input. 

```c
Token LexicalAnalyzer::GetToken() {
   input.GetChar(c); //read input stream and stores it in the variable "c"
   switch (c) { // check the value of "c"
       case '=': // if c is = then
           input.GetChar(c); //read the next character!!
           if (c == '=') {
               tmp.token_type = EQEQ;
           } else if (c == '<') {
               tmp.token_type = EQLT;
           } else if (c == '>') {
               tmp.token_type = EQGT;
           } else
               tmp.token_type = ERROR;
           return tmp;

       default: // by default if "c" is not an equal sign, token type is set to ERROR
           tmp.token_type = ERROR;
           return tmp;
   }
}
```
If GetToken() is called four times, which of the following inputs will return a token whose type is ERROR?

1) =====<==
2) =<======
3) ======<=
4) ========
5) ===>====

Answer:3. Every run will do 2 char in sequence, and the first char has to be “=” then the following can be whatever except empty 

2. Parse Aa5a5A5555a5555E
Recall that, for a list of regular expressions, the function getToken() returns the next token from the input that matches one of the regular expressions. 

If there is more than one match, the longest match is returned. 
If there is more than one longest match, the token with the longest match that appears first in the list is returned. 
If there is no match, ERROR is returned.

If the function getToken() is called three times on input Aa5a5A5555a5555E until the end of input is reached, the sequence of tokens returned is the following (EOF refers to end of input):


<div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-22bc5c8f-7fff-8607-f477-1ac44b47fc0d">
letter 	=  a \| b \| c \| dLETTER =  A \| B \| C \| Ddigit  	 =  4 \| 5 \| 6 \| 7 \| 9
--
R1 =  (LETTER \|  digit  \|  !) • (letter • digit)* • (letter \|  digit)R2 =  (digit \|  ?  \|  !) • (letter* • digit*)* • (LETTER \| letter)R3 =  (LETTER \| digit \| ?) • (letter \| digit)* • (LETTER \| digit)R4 =  (digit • letter \| ? \| !) • (letter* • digit*) • (LETTER)

</div>


# CFG
# Scope
# Pointers
# Type equivalence
# Lambda Calculus
# Ocaml