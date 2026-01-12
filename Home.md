## Preface

Welcome to the place that describes our coding standard in detail, with the intent of highlighting all macroscopic and microscopic components to arrangement and placement of code and text. This coding standard is intended to exclusively speak to layout, formatting, naming, and code hygiene.

To reduce cognitive overhead when working across multiple languages, this coding standard emphasises consistency across boundaries - a unified style keeps the focus on the code rather than on switching between differing conventions. This means it's intentionally generalised so it can apply across most C‑influenced languages and common data formats, including Java, Objective‑C, JavaScript, TypeScript, Python, JSON, and XML.

### What Does This Not Do?

We maintain the philosophy that a coding standard strictly applies to layout and formatting, not covering code design.

For code design, you should read up on best practices, and generally follow the project's conventions.

That being said, your code should prioritise the following:
* Simplicity
* Usability
* Maintainability
* Dependability
* Cross-platform compatibility

Note that efficiency is explicitly not part of the list. Only make changes for efficiency after measuring the performance with [A/B Testing](https://en.wikipedia.org/wiki/A/B_testing) (prove it!), and be sure the changes do not sacrifice anything from the list above.

### Some Best Practices

Outside of the scope of this coding standard are some concepts better described by external sources:
* [Dogfooding](https://en.wikipedia.org/wiki/Eating_your_own_dog_food)
* [KISS](https://en.wikipedia.org/wiki/KISS_principle)
* [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself)
* [SOLID](https://www.geeksforgeeks.org/system-design/solid-principle-in-programming-understand-with-real-life-examples/)
* [Proudly Found Elsewhere](https://hbswk.hbs.edu/archive/5258.html)
  * Opposite of [Not Invented Here](https://www.webopedia.com/TERM/N/not_invented_here_syndrome.html)
* [C++ Design Patterns](https://www.geeksforgeeks.org/system-design/modern-c-design-patterns-tutorial/)

## Getting Started

On your first read of the coding standards, it is suggested to get the overall feel of the style by going through the following sections firstly, in the order listed.
* [General Whitespace](https://github.com/SquarePine/SquarePineCodingStandards/wiki/General-Whitespace)
* [Language](https://github.com/SquarePine/SquarePineCodingStandards/wiki/Language)
* [Documentation](https://github.com/SquarePine/SquarePineCodingStandards/wiki/Documentation)

## Influences

* [JUCE Coding Standards](https://www.juce.com/learn/coding-standards)
* [ISO CPP Core Guidelines](https://github.com/isocpp/CppCoreGuidelines)
* [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)