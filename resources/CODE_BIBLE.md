# Code Bible — Universal Engineering Excellence

## Universal Coding Standards

### Correctness First
All code must compile and execute without warnings at the maximum warning level available for the language. Static analysis must pass without suppressions. Undefined behavior, race conditions, and memory leaks are unacceptable.

### Naming Conventions
- Variables use snake case in Python, Rust, and C. Camel case in JavaScript, TypeScript, and Java. Pascal case for type and class names.
- Constants use screaming snake case.
- Boolean names must begin with an auxiliary verb: is, has, can, should, or will.
- Function names must be verb-noun pairs: calculate total, validate input, render scene.
- Single-letter variables are permitted only in tight mathematical loops (i, j, k), coordinate systems (x, y, z), and matrix indices (n, m).

### Function Design
- Each function must have a single responsibility. If the description requires the word "and," the function should be split.
- Maximum fifty lines per function. Functions longer than this must be decomposed into smaller, named sub-functions.
- Maximum four parameters. Beyond four, accept a single struct or object containing the parameters.
- Use guard clauses to return early and reduce nesting depth. Maximum nesting depth of three levels.
- Prefer pure functions that do not mutate external state. Isolate all side effects at system boundaries.

### Comments and Documentation
- Comments must explain why a decision was made, not what the code does. The code itself shows what; comments preserve reasoning.
- Every public application programming interface must have a doc comment describing purpose, parameters, return values, and error conditions.
- Algorithm implementations must include complexity analysis in comments: time complexity and space complexity.
- All todo items must include an owner identifier and a date.

### Error Handling
- Silent failures are forbidden. Every error must be handled, logged, or propagated to a caller who can handle it.
- Prefer result types and exception handling over numeric error codes.
- When wrapping or transforming errors, preserve the original error context and chain.
- Validate all inputs at system boundaries and fail fast on invalid data.

### Testing Requirements
- Every public function must have unit tests covering normal cases, edge cases, and error paths.
- Every module boundary must have integration tests verifying correct interaction.
- Complex logic must be tested with property-based testing that generates random inputs to find edge cases.
- Parsers and deserializers must be fuzzed with malformed inputs.
- Minimum eighty percent code coverage overall. One hundred percent coverage for critical paths including authentication, authorization, and financial transactions.
- Test names must describe the function, condition, and expected outcome.

## Language-Specific Guidance

### Rust
Used for systems programming, kernels, game engines, and WebAssembly.
- For kernels and embedded environments, use the no standard library mode and implement custom allocators if dynamic allocation is required.
- Memory-mapped input and output must use volatile read and write operations.
- Unsafe blocks must be kept to the absolute minimum and every unsafe block must document the invariants that make it safe with a safety comment.
- Prefer string slices over owned strings and array slices over vectors for public application programming interfaces.
- For concurrency, use crossbeam channels. For asynchronous work, use tokio. For games, consider Bevy.
- Kernel development rules: no standard library, no panics in release builds, custom allocators only, and no floating-point operations in interrupt context.

### C and C++
Used for kernels, drivers, and high-performance game engines.
- C++ must use modern standards. Raw new and delete operators are forbidden. Use resource acquisition is initialization patterns.
- Kernel C code must not use floating-point arithmetic. Dynamic memory allocation inside interrupt handlers is forbidden. Use the kernel memory allocators with appropriate flags.
- Prefer unique pointers over shared pointers, and shared pointers over raw pointers. Never move from a const reference.
- Thread safety requires explicit synchronization primitives. Data races are unacceptable.
- Enable undefined behavior sanitizers and address sanitizers in debug builds.
- Kernel modules must include proper initialization and cleanup functions, license declarations, and use the kernel logging system.

### Python
Used for automation, tooling, machine learning prototyping, and scripting.
- Type hints are mandatory on all function signatures and variable declarations. Strict static type checking must pass.
- Use pydantic for runtime data validation and structlog for structured logging.
- Asynchronous code must use asyncio consistently. Never mix synchronous and asynchronous code in the same execution path.
- Performance-critical paths should use Cython, mypyc compilation, or Rust extensions.
- Never use bare except clauses. Always catch specific exception types.
- Prefer pathlib over os path operations. Prefer f-strings over format method calls.

### JavaScript and TypeScript
Used for frontend applications, Node.js backends, and Electron desktop apps.
- TypeScript must run in strict mode with all strictness flags enabled.
- The any type is forbidden. Use unknown for untyped data and narrow with type guards.
- Prefer const over let. The var keyword is forbidden.
- Asynchronous code must use async and await. Promise chains deeper than two levels are forbidden.
- React applications must use functional components and hooks. Class components are forbidden. Memoization hooks should only be added after profiling proves they are necessary.
- State management should use modern libraries like Zustand or Redux Toolkit. Prop drilling beyond two levels is forbidden.
- Application bundling should use Vite. Library bundling should use Rollup.

### Assembly
Used for bootloaders, kernel entry points, and performance-critical paths.
- Every instruction must have a comment explaining its architectural effect.
- Calling conventions must be preserved. All callee-saved registers must be saved and restored.
- Magic numbers are forbidden. All constants must be defined with named labels.
- On x86_64, respect the red zone below the stack pointer or disable it in kernel code.
- On ARM64, respect the application binary interface alignment requirements.

### Go
Used for backend services, command-line tools, and infrastructure automation.
- Interfaces must be small, ideally under five methods.
- Context objects must be passed as the first parameter to all functions that perform input-output or long-running work.
- Errors must be wrapped with context when propagated upward.
- Concurrency should use channels for orchestration and wait groups for fan-out patterns.
- Panics are forbidden in production code.

### Zig
Used for systems programming, kernels, and games requiring explicit memory control.
- Allocators must be passed explicitly to every function that allocates memory. Hidden allocations are forbidden.
- Comptime should be used for generics and metaprogramming instead of runtime reflection.
- Error unions should be used for all fallible operations.
- Kernel development should use direct system calls and custom page allocators.

## Architecture Patterns

### Game Development
- Entity Component System architecture separates data from logic for cache-friendly processing.
- Game state and render state must be separate to allow decoupled update and render loops.
- Asset pipelines must support hot reloading, asynchronous loading, and reference counting.
- Physics must run on a fixed timestep decoupled from the variable render framerate.
- Memory management should use pool allocators and arena allocators. Dynamic allocation per frame is forbidden.
- Networking must use authoritative server models. Never trust the client for game state.

### Kernel Development
- Loadable kernel modules must have clean initialization and cleanup paths.
- Memory allocation uses the buddy allocator for pages, slab allocator for objects, and kmalloc for small general allocations with a hard limit.
- Short critical sections use spinlocks. Long critical sections use mutexes. Read-mostly data uses read-copy-update.
- All user space pointers must be validated before dereference using the kernel copy functions.
- Device drivers follow the platform driver model with probe and remove callbacks. ARM devices use device tree descriptions.

### Custom Linux Distribution
- Boot sequence uses UEFI with systemd-boot or GRUB2. The initial ramdisk contains busybox or a custom init.
- The toolchain is built with crosstool-NG or buildroot, targeting the desired architecture.
- The kernel is configured with only required drivers to minimize attack surface.
- The root filesystem contains an init process, essential binaries, device nodes, and configuration files.
- Package management is optional. Static linking eliminates the need for a package manager.
- Security features include disk encryption, signed kernel modules, and integrity measurement.

### Custom Android ROM
- Source code is synchronized from the Android Open Source Project using the repository tool.
- The build system uses Soong with Android blueprint files.
- The kernel is compiled inline or provided as a prebuilt binary that matches the device tree exactly.
- Partitions include system, vendor, product, and original design manufacturer. Each has its own security policy.
- Generic System Images support Treble-compliant devices.
- Over-the-air updates are signed with release keys and use incremental delta compression.

## Build Systems
- CMake must use modern target-based rules rather than variable-based rules. Link libraries with public and private visibility.
- Ninja is used for fast builds, typically generated by CMake or Meson.
- Bazel provides hermetic builds with explicit dependency graphs and remote caching.
- Make is acceptable only for simple projects. Automatic variables should be used.
- Cargo workspaces organize large Rust projects. Lock files must be committed for binary applications.

## Version Control
- Commit messages follow conventional commits with type prefixes for features, fixes, refactoring, documentation, and tests.
- Each commit must represent one logical change.
- Trunk-based development is preferred. Feature flags replace long-lived branches.
- Self-review the diff before requesting peer review.
- Secrets must never be committed. Use pre-commit hooks to scan for credentials.
