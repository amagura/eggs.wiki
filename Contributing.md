# Things To Install

## Must Haves
1. [Chicken Scheme](http://www.call-cc.org/)
 * Arch Linux: `pacman -S chicken --needed`
2. install (GNU) Make / C compiler
 * Arch Linux: `pacman -S base-devel --needed`
3. install [bats](https://github.com/sstephenson/bats)
 * Arch Linux: available in AUR: `bats-git`

## Optional
1. libbsd
 * Arch Linux: `pacman -S libbsd --needed`

# Things To Read
1. [Chicken Scheme Egg Tutorial](http://wiki.call-cc.org/eggs%20tutorial#managing-and-hosting-eggs)

# Style
In general, try to follow the style used in the [Linux kernel](https://www.kernel.org/doc/Documentation/CodingStyle).  
All deviations/clarifications, and _only_ deviations/clarifications, should be listed below.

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
No `_t` suffix on struct names please: Names that end with ‘_t’ are reserved for additional type names<sup>[a](http://www.gnu.org/software/libc/manual/html_node/Reserved-Names.html)</sup>.

## Functions

### Return type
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

### Inline
Use the `INLINE` macro, please, when defining an `inline` function.  This allows the `extra/test.c` file to include the `trunk/<MAIN>.c` file without loosing any inline functions.

__OK:__
```c
INLINE int
foobar(void)
```

__NOT OK:__
```c
inline int
foobar(void)
```