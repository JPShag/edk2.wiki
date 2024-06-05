# EDK II Build Instructions

The EDK II project has evolved its build process to reduce manual steps and simplify environment setup and configuration, enabling developers to quickly start writing firmware code. There are currently three high-level approaches to building EDK II, listed in recommended order:

1. **Develop with Containers**
2. **Build with Stuart**
3. **Direct Build**

## Build Option Comparison

### 1. Develop with Containers

Containers have become widely adopted in software development due to their performance, portability, and consistency. TianoCore leverages containers for both server-side builds (e.g., for pull requests and continuous integration) and local developer builds. The TianoCore project maintains containers in the `tianocore/containers` repository.

**Advantages:**
- Quick setup with well-defined, ready-to-go images.
- Consistent build environments.
- Easy reproduction, fixing, and deployment of issues.

**Recommendation:**
If you want to get started quickly and receive the best support, begin with the container instructions.

### 2. Build with Stuart

Before the adoption of containers, building involved many manual steps, such as downloading compilers, managing dependencies, and running specific commands. These tasks have been streamlined into a tool called "Stuart." Stuart orchestrates the setup of the build environment and simplifies the build process.

**Advantages:**
- Reduces manual steps.
- Orchestrates underlying steps needed for building.
- Used by containers and CI systems.
- Running CI locally with Stuart aligns with the project's CI checks, making code contributions smoother.

**Recommendation:**
If you prefer a local build environment without using containers, it is recommended to use Stuart.

### 3. Direct Build

At the core of the build process is an application called `build`. Containers and Stuart eventually call `build` to compile the code. Historically, `build` was the primary method for building EDK II before the introduction of containers and Stuart.

**Advantages:**
- Direct control over the build process.

**Disadvantages:**
- Requires more manual steps.
- Lacks the features and automation provided by containers and Stuart.

**Recommendation:**
You can still use `build` directly if you prefer, but be prepared for more manual configuration and setup.

## Summary

For a quick and supported start, use containers. For a local build environment with streamlined setup, use Stuart. For manual control and traditional methods, use `build` directly. Each method ultimately produces a working firmware image, but the level of automation and ease of use varies.

Choose the approach that best fits your workflow and project requirements to efficiently build and develop with EDK II.