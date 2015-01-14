

# Style
In general, try to follow the style used in the [Linux kernel](https://www.kernel.org/doc/Documentation/CodingStyle).  
All deviations should be listed below.

## Whitespace
No extra whitespace between the last character and EOL

Where `$` is the EOL marker:

__OK:__
```c
// foo bar$
```

__NOT OK:__
```c
// foo bar $
```

### Indent
use 2 spaces instead of literal tabs

## Structs
No `_t` suffix on struct names please: Names that end with ‘_t’ are reserved for additional type names<sup>a</sup>, instead append `_def` as necessary. No `typedef`s.

__OK:__
```c
struct foo {
  int bar;
};
```

__OK:__
```c
struct foo_def {
  int bar;
} foo;
```

__NOT OK:__
```c
struct foo_t {
  int bar;
};
```

__NOT OK:__
```c
struct foo_def {
  int bar;
} foobar; // foobar does not clash with `foo`; no `_def` is necessary
```

## Functions

A function's return type belongs on it's own line:

__OK:__
```c
int
main(void)
/*...*/
```

__NOT OK:__
```c
int main(void)
/*...*/
```