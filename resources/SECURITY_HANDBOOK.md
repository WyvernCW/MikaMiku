# Security Handbook — Adversarial-Grade Hardening

## Threat Model
Assume the adversary possesses the following capabilities:
- Access to source code or the ability to reverse engineer binaries
- Network position enabling man-in-the-middle attacks
- Time and resources for fuzzing, symbolic execution, and side-channel analysis
- Knowledge of common vulnerabilities and zero-days in third-party dependencies
- Social engineering capabilities against team members and users

## Secure Coding Standards

### Input Validation
- Never trust any input regardless of source. Validate length, type, range, encoding, and structure.
- Complex input should be parsed with formal grammars or parser combinators, not regular expressions.
- Sanitize all data at trust boundaries including network sockets, file handles, user interfaces, and inter-process communication channels.
- Reject invalid input immediately. Fail in a closed and safe state, not an open state.

### Memory Safety
- Rust projects should forbid unsafe code where possible. Every unsafe block must be audited and documented with explicit safety invariants.
- C and C++ projects must use standard containers instead of raw buffers. Address sanitizer, undefined behavior sanitizer, and memory sanitizer must be enabled in debug builds.
- Every array access must be bounds-checked. Integer overflow must use checked arithmetic operations.
- Smart pointers and resource acquisition is initialization patterns prevent use-after-free. Manual memory deallocation in C++ is forbidden.
- Format strings must be literal constants. User-controlled format strings are a critical vulnerability and are forbidden.

### Cryptography
- Rolling your own cryptographic primitives is forbidden. Use only vetted libraries.
- Randomness for security purposes must come from cryptographically secure pseudo-random number generators. Standard library random functions are forbidden for keys, tokens, or passwords.
- Password storage must use Argon2id with a minimum of fifteen megabytes of memory and three iterations.
- Symmetric encryption must use authenticated encryption modes. Electronic codebook mode is forbidden. Every encryption operation must use a unique nonce.
- Asymmetric signatures should use Ed25519. Key exchange should use X25519. RSA is acceptable only for legacy compatibility with four thousand ninety-six bit keys.
- Key management must use hardware security modules, trusted platform modules, or key management services. Hardcoded keys are forbidden. Rotation must occur at least quarterly.
- Transport layer security must use version one point three minimum. Certificate pinning is required for mobile applications.

### Authentication and Authorization
- Multi-factor authentication must use time-based one-time passwords or WebAuthn. SMS-based authentication is forbidden due to SIM swap attacks.
- Session tokens must be cryptographically random with at least two hundred fifty-six bits of entropy. Cookies must be marked HttpOnly, Secure, and SameSite Strict.
- JSON web tokens should only be used as short-lived access tokens under fifteen minutes. Refresh tokens must be stored in HttpOnly cookies.
- Role-based access control assigns permissions by role. Attribute-based access control provides fine-grained control over individual resources.
- OAuth public clients must use proof key for code exchange. State parameters prevent cross-site request forgery in OAuth flows.

### Web Security
- Cross-site scripting prevention requires context-aware output encoding and content security policy headers. Inline scripts are forbidden.
- Cross-site request forgery prevention uses double-submit cookies and SameSite attributes.
- SQL injection prevention requires parameterized queries exclusively. Object-relational mapper usage is not sufficient; verify that prepared statements are used internally.
- Command injection prevention forbids passing user input to system execution functions. Use allowlists of permitted commands.
- Server-side request forgery prevention requires validating and sanitizing all URLs. Private IP ranges, localhost, and cloud metadata endpoints must be blocked.
- Path traversal prevention requires canonicalizing all paths before use. Chroot jails or sandboxing provide additional defense.
- XML external entity attacks are prevented by disabling external entities in all XML parsers. Prefer JSON for data interchange.
- Insecure deserialization is prevented by never deserializing untrusted data with native formats. Use schema-validated formats with strict validation.

### Network Security
- Zero trust architecture requires authenticating every request, every microservice interaction, and every user session.
- Mutual transport layer security is required for all service-to-service communication.
- Firewalls must default to deny. Allow rules must be explicit and stateful.
- Distributed denial of service mitigation requires rate limiting per IP address and per user account. Content delivery networks absorb volumetric attacks.
- Domain name system security requires DNSSEC for all zones. Internal queries should use DNS over HTTPS or DNS over TLS.

### Kernel and Systems Security
- Address space layout randomization must be enabled at the maximum level.
- The stack and heap must be non-executable. Stack canaries must be enabled. Control flow integrity must be enforced.
- Mandatory access control through SELinux or AppArmor must run in enforcing mode, never permissive.
- System calls must be filtered with seccomp using a whitelist approach.
- Linux namespaces provide isolation for processes, networks, mounts, inter-process communication, hostnames, users, and cgroups.
- Linux capabilities should be dropped entirely and added back only for specific required operations.
- Kernel pointers must be hidden from user space. Kernel messages must be restricted. Process tracing must require explicit permission.

### Android ROM Security
- Verified boot uses dm-verity for the system partition and Android verified boot version two.
- File-based encryption uses AES-256-XTS with strong biometric binding.
- SELinux security policies must be strict in release builds. Permissive mode is forbidden.
- Trusted execution environments handle key storage, digital rights management, and biometric data.
- OEM unlock must be disabled in release builds. The OEM lock fuse must be burned after verification.
- Over-the-air updates must be signed with release keys. Incremental deltas must be cryptographically verified.
- Application isolation requires each application to run under a unique user identifier. Shared user identifiers are forbidden in production.

### Game Security
- The client is assumed compromised. The server is authoritative for all game state.
- Player movement must be validated server-side for speed, position bounds, and teleport detection.
- In-game economy transactions must be validated server-side. The client is view-only.
- Sensitive memory values should be obfuscated, not encrypted. Encryption implies decryptability.
- Network protocols must be encrypted and include replay attack prevention through sequence numbers and timestamps.
- Cheat detection combines statistical analysis, behavioral heuristics, and hardware fingerprinting within privacy regulations.

### Supply Chain Security
- All dependencies must be pinned to exact versions using lock files.
- Dependency audits must run continuously to detect known vulnerabilities.
- Every release must include a software bill of materials.
- Builds must be reproducible: identical source code must produce bit-for-bit identical binaries.
- All releases must be cryptographically signed. Signatures must be verified in continuous integration pipelines.
- Container images must use minimal base images without package managers or shells where possible. Containers must not run as root. Filesystems should be read-only.
