# Cajson : Backend C

## sum.cj

> cj sum.cj -o sum.c

sum.cj

```cj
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

sum.c

```
#include <cajson.h>

obj_t sum(obj_t n) {
  obj_t i=obj(1);
  obj_t s=obj(0);
  while (i<=n) {
    s = s.add(i);
  }
  return s;
}

print(add(obj('sum(10)='), sum(10)))
```

## sum_t.cj

> cj sum_t.cj -o sum_t.c

sum_t.cj

```cj
sum:fn(n?int)?int {
  i=1
  s=0
  while (i<=n) {
    s = s + i
  }
  return s
}

print('sum(10)='+sum(10))
```

sum_t.c

```cj
#include <cajson.h>

int sum(int n) {
  int i=1;
  int s=0;
  while (i<=n) {
    s = s + i;
  }
  return s;
}

print(add(obj("sum(10)="), obj(sum(10)));
```



