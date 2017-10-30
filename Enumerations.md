## Use Enumerations Over 32-bit Integral Constants & Macros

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
/** This is the worst thing you can do
    because you're throwing away type safety:
*/
#define valueA 0x0A
#define valueB 0x0B
#define valueC 0xFF
#define valueD 0xF0
```