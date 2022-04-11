# Type traits

ratl provides a set of type traits missing from the STL, trying to complete the standard type_traits 

## Function signature traits

`ratl::arg_type<n, signature>` allows to obtain the type of the `n`th argument of the given function signature; `ratl::return_type<signature>` extracts the return type of the given signature and `ratl::number_of_args<signature>` is able to count its arguments.

Every trait provides its _t or _v alias, just like every STL trait after C++17.

```
ratl::arg_type_t<0, void()>; //-> void
ratl::arg_type_t<0, void(int)>; //->int
ratl::arg_type_t<1, void(int, char)>; //->char

ratl::number_of_args_v<void(int, char)>; //->2

ratl::return_type_t<int()>; //->int
``` 

## Check existence of generic member

ratl provides the macro `MAKE_EXISTENCE_VERIFIER(arg)` that can dynamically build a generic member existance verifier. It is mandatory to call this macro outside any block, any class and any namespace. Given an `arg` it generates the trait `ratl::has_arg<class>` and the respective `ratl::has_arg_v<class>`.

```
struct foo
{
    int bar; 
}

MAKE_EXISTENCE_VERIFIER(bar)

has_bar_v<foo>; //-> true
```
