# Metaprogramming - script

## **0. Intro**
Greetings, and explaining the core idea of metaprogramming which is writing code that inspects, modifies, or generates other code.


## **1. Python: Introspection**
* **Step 1: Base Class Walkthrough:** Defining introspection as the ability to read an object's type, attributes, and structure at runtime without changing its state. Walking through the `User` class annotations, `__init__`, `promote()`, and the `user` instance to establish the baseline code.
* **Step 2: `type(user)` vs. `type(User)` (Classes as Objects):** Showing that calling `type(user)` identifies `user` as an instance of `User`, whereas calling `type(User)` reveals that the class itself is a runtime object whose type is `type`. This illustrates Python's fundamental rule that everything, including classes and functions, is an object.
* **Step 3: Low-Level Proof in CPython Memory (`gdb`):** Pausing the running Python process in GDB and casting `User`'s memory address to CPython's internal `PyTypeObject` struct. Inspecting fields like `ob_type`, `tp_name`, and `tp_dict` directly in RAM proves that a Python class is backed by an actual C structure allocated on the heap.
* **Step 4: Runtime Metadata (`isinstance()`, `__dict__`, `__annotations__`):** Returning to standard Python code to demonstrate inheritance-aware type checks via `isinstance()` using a subclass (`User2`). Examining `user.__dict__` shows how instance attributes are stored in a plain dictionary, while `User.__annotations__` exposes type hints at runtime which is the exact mechanism powering libraries like Pydantic and FastAPI.
* **Step 5: `dir()`, `inspect`, and Handoff:** Comparing the raw, noisy output of `dir(user)` against structured introspection tools from the `inspect` module, such as `inspect.signature()` and `inspect.getsource()`. Concluding the section by handing over to the co-presenter to move from reading metadata to acting on it dynamically.


## **2. Python: Reflection**
* **Step 1: Dynamic Lookup with `getattr()` and `hasattr()`:** Reading attributes on `user` by passing field names dynamically via variables (including fallback defaults when an attribute is missing). Defining `__getattr__` directly inside `User` demonstrates how `hasattr()` works under the hood: normal lookup finds existing methods like `promote` immediately, whereas missing attributes trigger `__getattr__` and cause `hasattr()` to catch the raised `AttributeError` and return `False`.
* **Step 2: Runtime Mutation with `setattr()` and `delattr()`:** Dynamically updating existing attributes (`role`) and attaching brand-new attributes (`active`) to `user` at runtime, inspecting the immediate changes in `user.__dict__`, and removing fields cleanly with `delattr()`.
* **Step 3: Dynamic Method Calls and Class Creation via `type()`:** Retrieving the bound method `user.promote` by name, verifying it with `callable()`, and invoking it dynamically to mutate `user.role`. Finally, calling three-argument `type(name, bases, dict)` constructs a new helper class at runtime, bridging reflection with decorators and metaclasses.


## **3. Python: Decorators**
* **Step 1: Function Decorators and Execution Timing:** Explaining `@decorator` syntax as syntactic sugar by wrapping `User` methods such as `promote` to add logging or execution checks. Highlighting the distinction between code executed once at decoration time (when the function is defined) and code executed on every call to the wrapped method.
* **Step 2: Preserving Function Metadata (`functools.wraps`):** Showing what goes wrong when a plain wrapper closure replaces a method - overwriting `__name__`, `__doc__`, and `inspect.signature()` with the wrapper's own metadata. Applying `@functools.wraps` restores the original attributes and sets `__wrapped__`, ensuring introspection and documentation tools continue to work properly.
* **Step 3: Parameterized Decorators (Decorator Factories):** Extending the pattern to accept configuration arguments (for example, `@require_role("admin")` or audit tags) by introducing an outer factory function that returns the actual decorator. This demonstrates how decorators become reusable, configurable building blocks across domain methods.
* **Step 4: Class Decorators:** Applying a decorator directly to `User` to automatically register classes in a central registry dictionary or attach shared metadata attributes. Class decorators offer a lightweight way to customize or track classes immediately after creation without altering their inheritance hierarchy.


## **4. Python: Dynamic Code**
* **Step 1: `compile()`, `eval()`, and `exec()`:** Contrasting `eval()` (which evaluates a single Python expression and returns its value) with `exec()` (which executes arbitrary statements, loops, or class/function definitions). Demonstrating how `compile()` turns source strings into reusable bytecode objects and how passing explicit `globals` and `locals` dictionaries controls the execution scope.
* **Step 2: Runtime Code Generation and `ast` Inspection:** Generating dynamic helper functions or computed properties for `User` at runtime from structured definitions. Introducing the `ast` module (`ast.parse()`, `ast.walk()`, and `ast.NodeVisitor`) to show how Python parses source text into an Abstract Syntax Tree that can be inspected or validated before compilation.
* **Step 3: Security Risks and Safe Parsing (`ast.literal_eval()`):** Explaining why passing untrusted user input to `eval()` or `exec()` leads to arbitrary code execution, and why naive sandboxing attempts (such as clearing `__builtins__`) can still be bypassed via object hierarchy traversal. Demonstrating `ast.literal_eval()` as the safe standard-library alternative for parsing Python data literals without executing code.


## **5. Python: Metaclasses**
* **Step 1: Classes as Instances of `type`:** Connecting back to three-argument `type()` from the reflection section and showing that `type` is the default metaclass responsible for constructing class objects. Subclassing `type` allows developers to intercept and customize the class creation pipeline itself, not just instance creation.
* **Step 2: Overriding `__new__` (and `__init__`):** Walking through the `(mcs, name, bases, namespace)` arguments passed to `__new__` before a class object is allocated. Demonstrating how a metaclass can inspect, wrap, or transform methods and attributes inside `namespace` while a `User`-like class is being defined.
* **Step 3: Enforcing Structural Rules and `__init_subclass__`:** Using a metaclass to enforce architectural contracts at class definition time such as requiring specific type annotations, methods, or naming conventions on `User` subclasses and raising `TypeError` immediately if violated. Concluding with a practical comparison showing when Python's simpler `__init_subclass__` hook achieves the same goal without metaclass complexity.


## **6. C++26: Reflection Library**
* **Step 1: Header `<meta>`, the `^^` Operator, and `std::meta::info`:** Transitioning to C++26 in Compiler Explorer using a `User` struct equivalent to the Python example. Introducing the `<meta>` standard header, which provides compile-time reflection utilities in the `std::meta` namespace, and the prefix reflection operator `^^` (such as `^^User` or `^^User::role`), which takes a language entity or expression and produces a value of type `std::meta::info`. Explaining that `std::meta::info` is an opaque compile-time metadata handle representing a declaration, type, or member, allowing programs to treat C++ declarations as first-class compile-time values rather than relying on fragile preprocessor macros.
* **Step 2: Querying Metadata with `std::meta` Functions:** Demonstrating how standard metafunctions in `std::meta` inspect a `std::meta::info` handle during compilation to extract concrete information such as an entity's identifier/name, its underlying type, or the list of non-static data members belonging to `User` (e.g., querying member reflections via `std::meta::nonstatic_data_members` and inspecting their names and types). Showing how these queries replace manual boilerplate or error-prone external code generators while keeping all reflection work strictly in the type/metadata layer.
* **Step 3: Evaluating Reflection Logic Inside `consteval` Functions:** Explaining why compile-time reflection in C++26 revolves around `consteval` (immediate functions), which are guaranteed to execute at compile time and produce constant results. Walking through how `consteval` functions receive `std::meta::info` values, filter or transform member metadata, and compute compile-time counts, field lists, or type checks that are evaluated before runtime even begins.
* **Step 4: Splicing (`[: ... :]`) and Zero-Overhead Code Generation:** Introducing the splice operator `[: ... :]` which does the reverse of `^^`: it turns a `std::meta::info` metadata handle back into an actual C++ syntactic construct such as a type, member access, or expression inside a template or `consteval` expansion. Demonstrating how combining `^^`, `std::meta` queries, and `[: ... :]` lets us iterate over `User`'s members at compile time to generate generic struct printing, field inspection, or serialization with zero runtime overhead and full C++ type safety.


## **7. Summary**
**Python Runtime vs. C++26 Compile-Time Recap:** Comparing the two approaches side by side: Python's runtime flexibility, mutable objects, and inspection overhead versus C++26's static type safety and compile-time code generation. Summarizing practical guidelines on choosing the simplest mechanism that solves the problem cleanly.

