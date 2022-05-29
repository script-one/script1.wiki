# Backend JavaScript

## sum.s1

> $ s1 sum.s1 -o sum.js

sum.s1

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

## mt.s1

> $ s1 mt.s1 -o mt.js

```s1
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

