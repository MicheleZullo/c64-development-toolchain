# c64-development-toolchain

This build pipeline compiles Commodore 64 programs directly from standard `.txt` source files. It automates lowercase tokenization, asset assembly, and isolated artifact deployment into dynamically generated 800KB virtual disk images (`.d81`), reducing the developer feedback loop to under one second.

The toolchain follows the **Convention over Configuration** principle, automatically deriving project names and isolating workspaces without requiring external configuration files or heavy IDE extensions.

## Key Architecture Advantages

- **Isolated Workspaces:** Automatically provisions a dedicated build directory named after the source file (e.g., `adventure.txt` creates `build-adventure/`). This prevents multi-project environments from overwriting artifacts and allows easy global `.gitignore` masking (via `build-*/`).
- **Single-Step Execution:** Tokenizes, builds, formats, and deploys the application inside a single automated run.
- **Automated .d81 Volume Provisioning:** Generates 3.5-inch virtual disk images (800KB) out of the box, providing sufficient storage matrix boundaries for large-scale narrative data, asset streaming, or generative AI assets without requiring manual disk swapping.
- **Optimized Feedback Loop:** Compiles the source stream and immediately hot-loads the resulting artifact into the VICE emulator (`x64sc`) using a non-blocking background process.
- **Dependency Minimization:** Relies strictly on standard Linux utilities combined with core VICE bin-tools (`petcat` and `c1541`).

## Prerequisites

The automation requires the standard VICE emulator toolset to be available in your system path. Install it via your package manager:

```bash
sudo apt update
sudo apt install vice
```

## Installation and Execution

1. Clone this repository or copy the `c64run.sh` script into your global path (e.g., `/usr/local/bin/c64run`).
2. Grant execution permissions to the script:
   ```bash
   chmod +x c64run.sh
   ```
3. Execute the pipeline by passing your raw BASIC text file as the first argument:
   ```bash
   c64run path/to/your/source.txt
   ```

## Technical Pipeline Phases

When executed, the automation architecture triggers four sequential phases:

1. **Environment Isolation:** Dynamically creates a localized `build-[project-name]/` directory and purges deprecated binaries inside that specific workspace.
2. **Text Normalization:** Transforms standard lowercase ASCII streams into valid uppercase PETSCII binary tokens using `tr` and `petcat`.
3. **Storage Mapping:** Invokes `c1541` to format a fresh `.d81` sector map named after the project and injects the compiled binary into the file allocation table as the auto-executable `start` sequence.
4. **Simulation Bootstrap:** Mounts the isolated disk image and executes `x64sc` via internal warp-mode autostart hooks while leaving the parent terminal shell active for continuous operations.

## Development Methodology

The architecture, core logic, and workspace isolation workflow of this toolchain were designed and architected by me. The code generation, syntax implementation, and script translations were executed by Generative AI under human supervision and technical validation.

## License

This project is licensed under the MIT License. It is free to use for retro-development infrastructure experiments and portfolio deployment.
