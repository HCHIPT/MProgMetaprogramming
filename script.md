# Metaprogramming - script

## **0. Intro**
* Greetings, quick explanation of the concept of metaprogramming
* Quick overview of how the session progresses using a running `User` example

## **1. Python: Introspection**
* **Step 1:** Introduction to introspection and walkthrough of the base `User` class and `user` instance
* **Step 2:** `type(user)` and `type(User)` – treating a class itself as an object
* **Step 3:** C-level proof in memory (`gdb`) – inspecting `PyTypeObject` (`ob_type`, `tp_name`, `tp_dict`)
* **Step 4:** Back to runtime code – `isinstance()` with inheritance (`User2`), `__dict__`, and `__annotations__`
* **Step 5:** `dir()`, the `inspect` module (`signature`, `getsource`), and handing over to the co-presenter


## **2. Python: Reflection**
* **Step 1:** `getattr()` and `hasattr()` – dynamic attribute lookup by name and demonstrating via `__getattr__` inside `User` that `hasattr()` calls `getattr()` and catches `AttributeError`
* **Step 2:** `setattr()` and `delattr()` – mutating and deleting attributes dynamically on `user` and observing `__dict__`
* **Step 3:** Dynamic method invocation (`callable()` on `user.promote`) and creating a new class at runtime with three-argument `type()`


## **3. Python: Decorators**
* **Step 1:** How function decorators work (`@decorator` syntax, decoration time vs. call time) on `User` methods (such as `promote`)
* **Step 2:** Preserving metadata with `functools.wraps` (`__name__`, `__doc__`, `__annotations__`, `__wrapped__`) and comparing behavior with and without it
* **Step 3:** Parameterized decorators (decorator factories, e.g., role/argument checks on `User` actions)
* **Step 4:** Class decorators – modifying or registering classes (e.g., registering `User` variants or handlers) after class creation


## **4. Python: Dynamic Code**
* **Step 1:** Evaluating expressions and executing statements dynamically with `eval()`, `exec()`, and `compile()` (including `globals` and `locals` namespaces)
* **Step 2:** Generating or transforming code at runtime (e.g., building simple helpers or inspecting/modifying an AST with the `ast` module)
* **Step 3:** Security risks of untrusted dynamic execution and safer alternatives such as `ast.literal_eval()`


## **5. Python: Metaclasses**
* **Step 1:** Classes as instances of metaclasses – inheriting from `type` and understanding class creation flow
* **Step 2:** Overriding `__new__` (and optionally `__init__` / `__prepare__`) to inspect or shape class attributes on `User`-like classes
* **Step 3:** Enforcing class design rules at definition time (e.g., required fields, methods, or naming conventions) and noting when `__init_subclass__` is simpler


## **6. C++26: Reflection Library**
* **Step 1:** Introducing `<meta>`, `std::meta::info`, and the reflection operator `^^` in Compiler Explorer using a C++ struct analogous to `User`
* **Step 2:** Querying metadata in `consteval` functions (names, types, data members) at compile time
* **Step 3:** Splicing (`[: ... :]`) and compile-time iteration/expansion to generate member-driven logic without runtime overhead


## **7. Summary**
Comparing Python's dynamic runtime metaprogramming with C++26's compile-time reflection and when to use each
