## Don't Use Exceptions, No Exceptions

C and C++ exceptions are prohibited in this codebase.

This is a deliberate, permanent design choice based on clarity, predictability, and maintainability.

Exceptions introduce hidden control flow, implicit contracts, and non‑local side effects that make code harder to reason about, harder to debug, and harder to guarantee across platforms, compilers, and build configurations. They also impose runtime and binary‑size costs that are unacceptable in performance‑sensitive or real‑time environments.

By removing exceptions entirely, we ensure that:
* all control flow is explicit
* all error paths are visible at the call site
* all contracts are documented and enforced intentionally
* behaviour is consistent across compilers, platforms, and optimisation levels
* debugging never involves invisible stack‑unwinding or half‑executed states

Codebases are to use explicit return types, status objects, and well‑defined error‑handling patterns. These mechanisms make failure modes predictable, testable, and easy to follow - without relying on hidden language machinery.

This is not a stylistic preference.
This is a foundational architectural rule.

Exceptions should ideally be disabled, marked unsupported, and generally not permitted under any circumstances (outside of required dealings with external libraries and native code).