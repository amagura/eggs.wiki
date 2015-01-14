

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

## Functions

Excepting prototypes, a function's return type belongs on it's own line:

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

__OK:__
```c
int prototype PARAMS((void));
```

__NOT OK:__
```c
int
prototype PARAMS((void));
```