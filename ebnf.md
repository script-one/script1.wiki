# Script1 -- EBNF

```EBNF
program = stmts

stmts = stmt*

block = { stmts }

stmt = block                     |
       import str as id          |
       function                  |
       class                     |
       while expr stmt           | 
       if expr stmt (else stmt)? |
       for id in expr stmt       |
       try stmt catch expr stmt  |
       throw expr                |
       (return|?) expr           |
       continue                  |
       break                     |
       assign

term = (await|new)? pid ( [expr] | . id | args )*

factor = (!-~) factor | Num | ( expr ) | term

map = { (str:expr)* }

item = Str | array | lambda | map | factor

bexpr = item (op2 expr)?

expr = bexpr (? expr : expr)

type = [^=),]*

field=id(:type)?

assign = (term|field) (= expr)?

param = field=expr

term = (await|new)? pid ( [expr] | . id | args )*

function = async? fn(:id)? id(params) block

class = class id extends id { function* }

param = id (:expr)?

array = [ expr* ]

map = { (str:expr)* }

pid = (@|$)? id

num : [0-9]+(.[0-9]*)?
str : '.*'
id  : [a-zA-Z_][a-zA-Z_0-9]*
```
