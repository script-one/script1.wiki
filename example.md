# Cajson examples

## Hello

```cajson
print('Hello World!')
```

## Function

```cajson

main:fn() {
  print('Hello World!')
}

main()
```

## Loop

```cajson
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

```cajson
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

file: mt.cj

```cajson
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
$ cj mt.cj

['一隻' '狗' '追' '一隻' '貓']
```

Strong typed

```cajson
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
