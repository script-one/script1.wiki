# Script1 examples

## Hello

```s1
print('Hello World!')
```

## Function

```s1

main:fn() {
  print('Hello World!')
}

main()
```

## Loop

```s1
sum:fn(n) {
  i=1
  s=0
  while (i<10) {
    s = s + i
  }
  return s
}

print('sum(10)='+sum(10))
```

Strong typed

```s1
sum:fn(n=0) {
  i=1
  s=0
  while (i<10) {
    s = s + i
  }
  return s
}

print('sum(10)='+sum(10))
```

## json

file: mt.s1

```s1
e2c:{dog:'狗' cat:'貓' a:'一隻' the:'這隻' chase:'追' bite:'咬'}

translate:fn(ewords) {
  cwords = []
  for (e in ewords) {
    cwords.push(e2c[e])
  }
  return cwords
}

c = translate(['a', 'dog', 'chase', 'a', 'cat'])
print(c)
```

run

```
$ s1 mt.s1

['一隻' '狗' '追' '一隻' '貓']
```

Strong typed

```s1
e2c:{dog:'狗' cat:'貓' a:'一隻' the:'這隻' chase:'追' bite:'咬'}

translate:fn(ewords=['']) {
  cwords = []
  for e in ewords {
    cwords.push(e2c[e])
  }
  return cwords
}

c = translate(['a' 'dog' 'chase' 'a' 'cat'])
print(c)
```
