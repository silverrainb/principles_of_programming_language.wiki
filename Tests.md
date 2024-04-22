# Regex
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
# CFG
# Scope
# Pointers
# Type equivalence
# Lambda Calculus
# Ocaml