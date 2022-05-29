# Syntax

## assign

```
name:value // cannot reassign to another value in this block
name=value // can be reassign to another value in this block
```

## local & global

A variable started with @ is a global variable

```
@x = 5
y = 3
{
   x = y
   @x = x+y+2
   print('x='+x)
}

print('@x='+x)
```

run

```
x=3
@x=8
```

## block & json

Each block is a closure (object) with (variable + binding)

```
{
name1:value1
name2:value2

x=1
y=2
z=x+y // the value of last statement will be returned 
}
```

## function

A function has no more than one parameter, multiple parameters not allowed.

However, you may use map to pass multiple parameters.

Weak typed

```
fn df({n, x, h=0.001}) {
  dy = f(x+h)-f(x)
  return dy/dx
}

print('df(x^2, 2)='+df(fn(x){x*x}, 2))
```

Strong typed

```
fn df({n?fn, x?float, h?float=0.001}) {
  dy = f(x+h)-f(x)
  return dy/dx
}
```

## scope

```
{
  x=3
  y=5
  {
     x=4
     z=y
     print('inner: x='+x)
     print('inner: y='+y)
     print('inner: z='+z)
  }
  print('outer: x='+x)
  print('outer: y='+y)
  print('outer: z='+z)
}

```

run

```
inner: x=4
inner: y=5
inner: z=5
outer: x=3
outer: y=5
outer: z=undefined
```
