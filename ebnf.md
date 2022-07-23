# Script1 -- EBNF

```EBNF
program = stmts

stmts = stmt*

block = { stmts }

stmt = block                     |
       import str as id          |
       function                  |
<<<<<<< HEAD
       class                     |
=======
       class id { function* }    |
>>>>>>> ad569ad82212e2f1df3e5b13d8ba404f9ee464b5
       while expr stmt           | 
       if expr stmt (else stmt)? |
       for id in expr stmt       |
       try stmt catch expr stmt  |
       throw expr                |
       (return|?) expr           |
       continue                  |
       break                     |
       assign

<<<<<<< HEAD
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
=======
assign = term(:type)?= expr

params = (assign*)

type = [^=),]*

function = fn(:id)? id(params) block

lambda = fn (params) { expr }

expr = bexpr (? expr : expr)

bexpr = item (op2 expr)?

item = str | array | lambda | map | factor

factor = (!-~) factor | num | ( expr ) | term
>>>>>>> ad569ad82212e2f1df3e5b13d8ba404f9ee464b5

term = (await|new)? pid ( [expr] | . id | args )*

<<<<<<< HEAD
function = async? fn(:id)? id(params) block

class = class id extends id { function* }

param = id (:expr)?
=======
pid = (@|$)? id
>>>>>>> ad569ad82212e2f1df3e5b13d8ba404f9ee464b5

array = [ expr* ]

map = { (str:expr)* }

<<<<<<< HEAD
pid = (@|$)? id
=======
args  = ( expr* ','? )
>>>>>>> ad569ad82212e2f1df3e5b13d8ba404f9ee464b5

num : [0-9]+(.[0-9]*)?
str : '.*'
id  : [a-zA-Z_][a-zA-Z_0-9]*
```
