# Systems Grimoire — Kernel, ROM, Game Engine, and Heavy Systems

## Philosophy
Systems programming is the discipline of writing software that other software depends on for its existence. There is no room for approximation, optimism, or hope. Every byte, every CPU cycle, every boundary condition, and every failure mode must be accounted for explicitly.

## Kernel Development

### Architecture Overview
The kernel sits between user space applications and hardware. User space programs invoke kernel services through system calls. The kernel manages processes, memory, filesystems, networking, and device drivers.

Key subsystems include:
- System call interface: the gateway from user space to kernel space
- Virtual file system: an abstraction layer over concrete filesystem implementations
- Scheduler: the completely fair scheduler for general tasks, real-time scheduler for latency-sensitive tasks, and deadline scheduler for time-critical tasks
- Memory management: the buddy allocator for physical pages, slab allocator for kernel objects, and virtual memory areas for process address spaces
- Network stack: TCP and IP implementation, netfilter for packet filtering, and extended Berkeley packet filter for programmable filtering
- Device drivers: character devices, block devices, and network devices
- Architecture-specific code: x86_64, ARM64, and RISC-V implementations

### Kernel Modules
Loadable kernel modules extend the kernel without requiring a reboot. Each module must provide initialization and cleanup functions. Modules must declare their license, author, and description. The initialization function returns zero on success or a negative error code on failure. The cleanup function reverses all initialization steps including memory deallocation, interrupt handler removal, and device unregistration.

### Memory Management in Kernel Space
Physical memory allocation uses the page allocator for contiguous pages and the slab allocator for frequent same-sized allocations. Small general allocations use kmalloc with a hard limit of one hundred twenty-eight kilobytes. Large virtual allocations use vmalloc which provides contiguous virtual addresses but not necessarily contiguous physical pages. Direct memory access memory must be allocated coherently so that the CPU and device see consistent data without explicit cache management.

User space pointers must never be dereferenced directly. The kernel provides copy functions that validate the user pointer, check permissions, and safely transfer data between user and kernel space. These functions return the number of bytes that could not be copied. A non-zero return indicates a partial failure that must be handled.

### Concurrency Primitives
Spinlocks are used for very short critical sections where the overhead of sleeping would exceed the cost of busy waiting. Spinlocks must never be held while sleeping or scheduling. Mutexes are used for longer critical sections and can sleep while waiting. Reader-writer semaphores allow multiple concurrent readers or a single writer. Read-copy-update provides zero-overhead reads for data that is read frequently and written rarely. Atomic operations provide lock-free manipulation of counters and flags. Sequence locks protect data that is written rarely and read frequently without the overhead of full locking.

### Interrupt Handling
Interrupt handling is split into two halves. The top half runs immediately when the interrupt fires. It performs the minimum necessary work: acknowledging the interrupt to the hardware, reading status registers, and scheduling the bottom half. The bottom half runs later at a lower priority and performs the bulk of the processing. For high-throughput network devices, the new API polling mode switches between interrupt-driven and poll-driven operation based on load.

### Device Tree
ARM and ARM64 systems describe hardware using a device tree rather than hardcoded platform data. The device tree is a hierarchical data structure that describes CPUs, memory, buses, and peripherals. Each node has a compatible string that the kernel uses to match the correct driver. Properties include register addresses, interrupt numbers, clock frequencies, and GPIO assignments.

## Android Kernel and ROM Development

### Build System
The Android Open Source Project uses a tool called repo to synchronize multiple Git repositories. The build system uses Soong, which reads Android blueprint files. The traditional lunch command selects the target device and build variant. The build produces system, vendor, boot, and recovery images.

### Device Tree Structure
Each supported device has a directory containing build rules, board configuration, product definitions, property files, and vendor blob extraction scripts. The board configuration specifies kernel settings, partition layouts, bootloader parameters, and hardware features. The product definition lists packages to include and system properties to set.

### Key Components
The bootloader must be unlockable to flash custom images. The kernel must match the device tree exactly. The ramdisk contains initialization scripts, security policies, and mount tables. The system partition contains the Android framework and applications. The vendor partition contains proprietary hardware drivers extracted from the stock firmware. The recovery partition contains a minimal environment for system updates and maintenance.

### Security Policy
Custom ROMs must maintain strict SELinux policies in release builds. Security denials during development can be analyzed to generate policy rules, but these rules must be audited and minimized before release. All executables and data files must have proper security labels.

## Custom Linux Distribution

### From Scratch Build Process
First, build a cross-compilation toolchain including binutils, the compiler, Linux kernel headers, and the C library. Then configure and compile the kernel with only the drivers needed for the target hardware. Next, construct a root filesystem containing an init process, essential binaries, device nodes, configuration files, and shared libraries. Finally, install a bootloader configured for the target firmware interface.

### Init Systems
Systemd provides a full-featured initialization system with service management, logging, networking, and timers. It is appropriate for desktop and server distributions. OpenRC provides a simpler service-oriented init system suitable for containers and lightweight systems. A custom init script running as process identifier one handles signal child to reap zombie processes, mounts proc and sys filesystems, and launches the user environment.

### Filesystem Layout
The root directory contains essential user binaries in bin, boot files in boot, device nodes in dev, configuration in etc, user homes in home, essential libraries in lib, removable media mount points in media, temporary mount points in mnt, optional software in opt, process information in proc, the root user home in root, runtime data in run, essential system binaries in sbin, system information in sys, temporary files in tmp, secondary hierarchy in usr, and variable data in var.

## Game Engine Architecture

### Core Game Loop
The game loop runs continuously while the application is active. Each iteration processes input events, updates game state using a fixed timestep for physics and a variable timestep for animation, submits rendering commands to the GPU, mixes and spatializes audio, and sends and receives network packets.

### Entity Component System
Entities are lightweight integer identifiers with no data and no logic. Components are plain data structures stored in contiguous arrays for cache efficiency. Systems are functions that query for entities possessing specific component combinations and transform their data. Archetypes represent unique component combinations and store entity data in fixed-size chunks. Queries filter archetypes in constant time.

### Renderer
The renderer abstracts over graphics application programming interfaces including Vulkan, Direct3D twelve, and Metal. A render graph describes the rendering pipeline as a directed acyclic graph of passes with automatic resource barrier insertion and memory aliasing. Culling occurs in three stages: frustum culling removes objects outside the camera view, occlusion culling removes objects hidden behind others, and detail culling removes objects too small to matter. The physically based rendering pipeline uses albedo, normal, metallic, roughness, ambient occlusion, and emissive material properties with image-based lighting for ambient illumination. Shadows use cascaded shadow maps for directional lights and cube maps for point lights.

### Physics
The physics simulation begins with broad phase collision detection using spatial acceleration structures to find potentially colliding pairs. Narrow phase detection determines exact contact points and penetration depths using algorithms appropriate to the shape types. The solver applies impulses to resolve collisions and constraints using sequential impulse or extended position based dynamics. The simulation runs at a fixed timestep decoupled from rendering to ensure deterministic behavior regardless of frame rate.

### Audio
Audio processing begins with spatialization using head-related transfer functions for headphone output or Ambisonics for speaker arrays. Mixing uses a bus architecture with separate buses for music, sound effects, and voice that feed into a master bus. Streaming audio is decoded in a background thread with double buffering to prevent underruns. Digital signal processing effects include convolution reverb, equalization, dynamic range compression, and peak limiting.

### Networking
The networking model assumes an authoritative server. Clients send inputs to the server, which simulates the world and broadcasts state snapshots. Clients predict their local state for responsiveness and reconcile with server corrections. The transport protocol uses unreliable datagrams with an added reliability layer. Delta compression sends only changed state between snapshots. All client inputs are validated server-side. The client is never trusted for position, state, or economy.

### Asset Pipeline
Assets are stored in efficient formats: glTF for three-dimensional models, KTX2 for textures, Ogg Vorbis for audio, and OpenType for fonts. The pipeline supports hot reloading through file system watchers. High-resolution assets stream in on demand with low-resolution placeholders shown initially. Texture compression uses block compression formats appropriate to the target platform.

### Memory Management
Frame data uses an arena allocator that is reset every frame. Fixed-size objects use pool allocators. Scoped work uses stack allocators following last-in-first-out discipline. Persistent data uses a general-purpose allocator optimized for games. GPU memory is organized into heaps for textures, buffers, and render targets with defragmentation performed using asynchronous copy queues.

## Embedded and Bare Metal

### Boot Sequence x86_64
The firmware initializes hardware and locates the boot device. The bootloader loads the kernel into memory and sets up long mode paging. The kernel entry point written in assembly configures the global descriptor table, interrupt descriptor table, and page tables before jumping to the high-level language code. The initialization sequence sets up memory allocation, the scheduler, device drivers, mounts the root filesystem, and executes the init program.

### Boot Sequence ARM64
The first bootloader in read-only memory loads the second bootloader. The second bootloader sets up dynamic random access memory and loads the secure monitor, trusted execution environment, and final bootloader. The final bootloader loads the kernel image and device tree blob into memory. The kernel decompresses itself, configures the memory management unit, and jumps to the kernel initialization function.

### Memory Management Unit ARM64
The memory management unit uses four-kilobyte granules with four translation levels for forty-eight-bit virtual addresses. Memory attributes distinguish normal cacheable memory, device memory with different ordering guarantees, and memory for direct memory access. Permission bits control execute and access rights for user and privileged modes. Translation lookaside buffer invalidation requires proper memory barriers after page table changes.

## Debugging and Profiling
Kernel debugging uses printk logging, dynamic debug controls, function tracing, performance counters, and remote debugging through the kernel debugger. Game debugging uses graphics frame capture tools, CPU profilers with instrumentation, and telemetry dashboards. Android debugging uses system tracing, simple performance counters, logcat, and shell dumps. General debugging uses memory error detectors, address sanitizers, thread sanitizers, and undefined behavior sanitizers.
