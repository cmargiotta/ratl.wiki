# Concepts

## Check existence of generic member

ratl provides the macro `MAKE_EXISTENCE_VERIFIER(arg)` that can dynamically build a generic member existance verifier. It is mandatory to call this macro outside any block, any class and any namespace. Given an `arg` it generates the concept `ratl::with_arg<class>`.

```
struct foo
{
    int bar; 
}

MAKE_EXISTENCE_VERIFIER(bar)

with_bar<foo>; //-> true
```