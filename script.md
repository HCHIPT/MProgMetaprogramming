## Metaprogramming - script

## **0. Intro**
Greetings, and explaining the core idea of metaprogramming which is writing code that inspects, modifies, or generates other code.



## **1. Python: Introspection**
* **Step 1: Base Class Walkthrough:** Defining introspection as the ability to read an object's type, attributes, and structure at runtime without mutating it, while walking through the `User` class annotations, `__init__`, `promote()`, and the `user` instance.
* **Step 2: `type(user)` vs. `type(User)` (Classes as Objects):** Demonstrating that `type()` identifies `user` as an instance of `User`, while calling `type(User)` reveals that the class itself is a runtime object whose type is `type`.
* **Step 3: Low-Level Proof in CPython Memory (`gdb`):** Pausing the Python process in GDB and casting `User`'s memory address to CPython's internal `PyTypeObject` struct to prove on the heap that a class is a C structure (`ob_type`, `tp_name`, `tp_dict`).
* **Step 4: Runtime Metadata (`isinstance()`, `__dict__`, `__annotations__`):** Returning to Python code to verify inheritance-aware type checks via `isinstance()` with a subclass (`User2`), inspect instance state inside `__dict__`, and read class type hints from `__annotations__`.
* **Step 5: `dir()`, `inspect`, and Handoff:** Comparing the noisy output of `dir(user)` against structured inspection via `inspect.signature()` and `inspect.getsource()` on `user.promote`, then handing over to the co-presenter for reflection.


## **2. Python: Reflection**
* **Step 1: Dynamic Lookup with `getattr()` and `hasattr()`:** Reading attributes by variable name at runtime (including fallback defaults), then adding `__getattr__` directly inside `User` to prove that `hasattr()` works by calling `getattr()` and catching `AttributeError` when normal lookup misses.
* **Step 2: Runtime Mutation with `setattr()` and `delattr()`:** Dynamically updating existing fields (`role`), attaching new instance attributes (`active`), observing live changes in `user.__dict__`, and removing attributes cleanly with `delattr()`.
* **Step 3: Dynamic Method Calls and Class Creation via `type()`:** Fetching the bound method `user.promote` by name, verifying it with `callable()`, invoking it dynamically, and constructing a brand-new helper class on the fly using three-argument `type(name, bases, dict)`.


## **3. Python: Decorators**
* **Step 1: Function Decorators and Execution Timing:** Showing how `@decorator` acts as syntactic sugar by wrapping `User` methods to log calls, while distinguishing code run at decoration time from code run at call time.
* **Step 2: Preserving Function Metadata (`functools.wraps`):** Demonstrating how an unwrapped closure overwrites `__name__`, `__doc__`, and `inspect.signature()`, and fixing this with `@functools.wraps` so introspection tools still see the original `User` method metadata.
* **Step 3: Parameterized Decorators (Decorator Factories):** Building a decorator that accepts configuration arguments (such as `@require_role("admin")` or retry/audit rules) by adding an outer factory function around the wrapper.
* **Step 4: Class Decorators:** Applying a decorator directly to `User` to automatically register classes in a lookup dictionary or attach shared metadata without altering inheritance.


## **4. Python: Dynamic Code**
* **Step 1: `compile()`, `eval()`, and `exec()`:** Explaining the difference between evaluating single expressions with `eval()`, executing multi-statement code blocks with `exec()`, and pre-compiling source strings into code objects via `compile()` using controlled `globals` and `locals` dictionaries.
* **Step 2: Runtime Code Generation and `ast` Inspection:** Generating dynamic helper functions or methods for `User` at runtime, and briefly parsing source code with `ast.parse()` / `ast.walk()` to inspect or validate syntax trees before execution.
* **Step 3: Security Risks and Safe Parsing (`ast.literal_eval()`):** Highlighting why running `eval()` or `exec()` on untrusted input leads to arbitrary code execution (and why naive `__builtins__` restrictions fail), demonstrating `ast.literal_eval()` for safely parsing data literals.


## **5. Python: Metaclasses**
* **Step 1: Classes as Instances of `type`:** Connecting back to three-argument `type()` from earlier and showing how subclassing `type` lets us intercept and control the class creation pipeline itself.
* **Step 2: Overriding `__new__` (and `__init__`):** Intercepting `(mcs, name, bases, namespace)` before a class object is constructed to inspect, wrap, or transform attributes and methods defined inside the class body.
* **Step 3: Enforcing Structural Rules and `__init_subclass__`:** Using a metaclass to validate design constraints at class definition time (e.g., requiring specific annotations or docstrings on `User` subclasses), and noting when Python's simpler `__init_subclass__` hook is the better tool.


## **6. C++26: Reflection Library**
* **Step 1: `<meta>`, `std::meta::info`, and `^^` in Compiler Explorer:** Switching to C++26 with a `User` struct equivalent, introducing the `<meta>` header, the reflection operator `^^` (`^^User`), and `std::meta::info` handles representing program entities at compile time.
* **Step 2: Compile-Time Introspection in `consteval`:** Querying entity properties inside `consteval` functions - extracting identifiers, inspecting types, and iterating over non-static data members of `User` during compilation.
* **Step 3: Splicing (`[: ... :]`) and Zero-Overhead Code Generation:** Using the splice operator `[: ... :]` together with compile-time expansion (`template for`) to turn `std::meta::info` back into C++ syntax, generating generic serialization or printing for `User` with zero runtime overhead.


## **7. Summary**
**Python Runtime vs. C++26 Compile-Time Recap:** Summarizing the architectural trade-offs - Python's flexibility, dynamic objects, and runtime cost versus C++26's strict type safety and compile-time code generation and when each mechanism is justified.
