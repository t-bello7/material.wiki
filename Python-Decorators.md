A Python decorator is a function that takes in a function and returns it
by adding some functionality.

In fact, any object which implements the special **call**() method is
termed callable.

So, in the most basic sense, a decorator is a callable that returns a
callable.

Basically, a decorator takes in a function, adds some functionality and
returns it.

``` python
def make_pretty(func):
    
    def inner():
        print("I got decorated")
        func()
        
    return inner


def ordinary():
    print("I am ordinary")
    
# Output: I am ordinary
```

Here we have created two functions:

1.  ordinary() that prints \"I am ordinary\"
2.  make_pretty() that takes a function as its argument and has a nested
    function named inner(), and returns the inner function.

``` python
ordinary()
```

``` console
    I am ordinary
```

When we call the `ordinary()` function normally, we get the output
`"I am ordinary"`. Now let\'s call it using the decorator function


``` python
def make_pretty(func):
    # define the inner function 
    def inner():
        # add some additional behavior to decorated function
        print("I got decorated")

        # call original function
        func()
    # return the inner function
    return inner

# define ordinary function
def ordinary():
    print("I am ordinary")
    
# decorate the ordinary function
decorated_func = make_pretty(ordinary)

# call the decorated function
decorated_func()
```

``` console
    I got decorated
    I am ordinary
```

### @ symbol with decorator {#-symbol-with-decorator}

Instead of assigning the function call to a variable, Python provides a
much more elegant way to achieve this functionality using the @ symbol.


``` python
def make_pretty(func):

    def inner():
        print("I got decorated")
        func()
    return inner

@make_pretty
def ordinary():
    print("I am ordinary")

ordinary()  
```

``` console
    I got decorated
    I am ordinary
```

Here, the `ordinary()` function is decorated with the `make_pretty()`
decorator using the `@make_pretty` syntax, which is equivalent to
calling `ordinary = make_pretty(ordinary)`.


### Decorating Functions with Parameters

The above decorator was simple and it only worked with functions that
did not have any parameters. What if we had functions that took in
parameters like:

``` python
def divide(a, b):
    return a/b
```

This function has two parameters, `a` and `b`. We know it will give an
error if we pass in `b` as `0`.

Now let\'s make a decorator to check for this case that will cause the
error.

``` python
def smart_divide(func):
    def inner(a, b):
        print("I am going to divide", a, "and", b)
        if b == 0:
            print("Whoops! cannot divide")
            return

        return func(a, b)
    return inner

@smart_divide
def divide(a, b):
    print(a/b)

divide(2,5)

divide(2,0)
```

``` console
    I am going to divide 2 and 5
    0.4
    I am going to divide 2 and 0
    Whoops! cannot divide
```

Here, when we call the `divide()` function with the arguments `(2,5)`,
the `inner()` function defined in the `smart_divide()` decorator is
called instead.

This `inner()` function calls the original `divide()` function with the
arguments `2` and `5` and returns the result, which is `0.4`.

Similarly, When we call the `divide()` function with the arguments
`(2,0)`, the `inner()` function checks that `b` is equal to `0` and
prints an error message before returning None.


### Chaining Decorators in Python

Multiple decorators can be chained in Python.

To chain decorators in Python, we can apply multiple decorators to a
single function by placing them one after the other, with the most inner
decorator being applied first.

``` python
def star(func):
    def inner(*args, **kwargs):
        print("*" * 15)
        func(*args, **kwargs)
        print("*" * 15)
    return inner


def percent(func):
    def inner(*args, **kwargs):
        print("%" * 15)
        func(*args, **kwargs)
        print("%" * 15)
    return inner


@star
@percent
def printer(msg):
    print(msg)

printer("Hello")
```

``` console
    ***************
    %%%%%%%%%%%%%%%
    Hello
    %%%%%%%%%%%%%%%
    ***************
```
The above syntax of:

``` python
@star
@percent
def printer(msg):
    print(msg)
```

is the same as

``` python
def printer(msg):
    print(msg)

printer = star(percent(printer))
```

The order in which we chain decorators matter. If we had reversed the
order as,

``` python
@percent
@star
def printer(msg):
    print(msg)
```

The output would be:
``` python
printer("Hello")
```

```console
    %%%%%%%%%%%%%%%
    ***************
    Hello
    ***************
    %%%%%%%%%%%%%%%
```