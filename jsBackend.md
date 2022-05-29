# Backend JavaScript

## sum.cj

> $ cj sum.cj -o sum.js

sum.cj

```
sum:fn(n) {
  i=1
  s=0
  while (i<=n) {
    s = s + i
  }
  return s
}

print('sum(10)='+sum(10))
```

sum.js

```
const sum=function(n) {
  i=1
  s=0
  while (i<=n) {
    s = s + i
  }
  return s
}

print('sum(10)='+sum(10))
```

## mt.cj

> $ cj mt.cj -o mt.js

```cj
e2c:{dog:'狗', cat:'貓', a:'一隻', the:'這隻', chase:'追', bite:'咬'}

translate:fn(ewords) {
  cwords = []
  for (e in ewords) {
    cwords.push(e2c[e])
  }
  return cwords
}

let c = translate(['a', 'dog', 'chase', 'a', 'cat'])
print(c)
```

mt.js

```
const e2c={dog:'狗', cat:'貓', a:'一隻', the:'這隻', chase:'追', bite:'咬'}

const translate = function(ewords) {
  cwords = []
  for (e in ewords) {
    cwords.push(e2c[e])
  }
  return cwords
}

let c = translate(['a', 'dog', 'chase', 'a', 'cat'])
print(c)
```

