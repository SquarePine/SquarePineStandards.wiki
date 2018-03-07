## Use Enumerations for Lists of Integral Constants

### Reasoning

* Type safety
* Grouping misc values together under a single scope.
  * Which can be further improved by using an `enum class`.
  * Helps ensure no conflicts with other static variables.
* Openness for specifying an underlying integral type, instead of the default 32-bit `int`.
* Avoids hacking via `const_cast`.
* Reducing developer overhead by avoiding the redundancy in specifying a type and declaration.

ie:

```c++
//Do this:
enum
{
    valueA = 0x0A,
    valueB = 0x0B,
    valueC = 0xFF,
    valueD = 0xF0
};
```

```c++
//Not this:
static const int valueA = 0x0A;
static const int valueB = 0x0B;
static const int valueC = 0xFF;
static const int valueD = 0xF0;
```

```c++
//Nor this:
static constexpr int valueA = 0x0A;
static constexpr int valueB = 0x0B;
static constexpr int valueC = 0xFF;
static constexpr int valueD = 0xF0;
```

```c++
//This is the worst thing you can do:
#define valueA 0x0A
#define valueB 0x0B
#define valueC 0xFF
#define valueD 0xF0
```

## Use Namespaces to Encapsulate and Group Constants

### Header File Rules

### Implementation File Rules