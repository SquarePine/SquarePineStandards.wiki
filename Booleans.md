## Philosophy

Boolean expressions should:

* communicate intent instantly.
  * If a reader has to mentally invert or decode a condition, it’s too complex.
* Use positive, intention‑revealing names.
  * eg: Prefer `isEnabled` over `isNotEnabled`.
  * Avoid negated verbs:
    * `disableFeature` becomes `enableFeature`.
* be clear and unambiguous.
  * Avoid vague names like flag, value, or state.
    
## Naming Conventions

Function names for `bool` are to start with a third-person indicative of the word _be_:

```c++
class Foo
{
public:
    bool isRunning() const;
    bool wasDoingSomethingImportant() const;
};
```

Boolean variables are to favour the same rules above, but in the event of a clashing name the variable must simply be a verb.

```c++
class Foo
{
public:
    Foo() = default;

    bool isRunning() const { return running; }
    bool hasCompletedAllActions() const { return hasCompletedFirstAction && hasCompletedSecondAction; }

private:
    bool running = false,
         hasCompletedFirstAction = false,
         hasCompletedSecondAction = false;
};
```

## General Comparisons

### Imply Comparisons, Excluding Pointers

Don't compare directly to `true` or `false` as this is implicit knowledge.

```c++
// Bad:
if (foo() == true)
    // Do stuff

// Good:
if (foo())
    // Do stuff
```

### Avoid Implicit Pointer Conversions

When checking if a pointer is null, do so explicitly.

```c++
// Bad:
if (myPointer)
    // Do stuff

// Good:
if (myPointer != nullptr)
    // Do stuff
```

### `!-operator` Formatting

* Use the !-operator to check for false booleans.
* Insert 1 space after the exclamation point.

```c++
// Bad
if (!bar()) // Hard to read.
    // Do stuff

// Good.
if (! bar())
    // Do stuff
```