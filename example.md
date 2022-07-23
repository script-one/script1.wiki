# Script1 examples

## Hello

```s1
name:='script1'
log('hello '+name)
```
run:

```
$ ./s1 -m prog/hello.s1 -o out/hello.js   
$ deno run out/hello.js
hello script1
```

## if

```s1
a:=3
b:=5
c:=0
if (a>b)
    c=a
else
    c=b
log('c=', c)
```

## while

```s1
i:=1
s:=0
n:=10
while (i<=n) {
    s=s+i
    i=i+1
}
log('sum(10)=', s)
```

## for

```s1
a := [5, 4, 3, 2, 1]

for o in a log(o)

for i in range(1, 10, 2) log(i)

for i in range(1, 10) {
    if (i == 2) continue
    log(i)
    if (i == 5) break
}
```

## function

```s1
fn:int sum(n) {
    s:=0
    for i in range(1, n+1) s=s+i
    return s
}

log('sum(10)=', sum(10))

```

## map

```s1
e2c:={'dog':'狗', 'cat':'貓', 'a':'一隻', 'the':'這隻', 'chase':'追', 'bite':'吃'}

fn:List translate(ewords) {
  cwords:=[]
  for e in ewords {
    cwords = push(cwords, e2c[e])
  }
  return cwords
}

c := translate(['a','dog','chase','a','cat'])
log(c)
```

run

```
$ ./s1 -m prog/mt.s1 -o out/mt.js         
$ deno run out/mt.js      
[ "一隻", "狗", "追", "一隻", "貓" ]
```
