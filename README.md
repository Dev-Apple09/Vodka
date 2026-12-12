# Vodka
Open-source PC recompilation and translation runtime for running Xbox Series S/X builds of games natively on Windows.

**Disclaimer:** This is an independent community archive / fork of `skuza-oss/vodka`. It is not affiliated with or endorsed by the original developer, nor does it include or distribute any copyrighted game assets or proprietary files.

**VODKA** is an open-source, high-performance Windows `x64` Direct3D 12 compatibility layer and desktop launcher designed to run user-supplied Xbox Series S/X builds natively on Windows PCs.

## Architecture & Features

Built primarily in Rust with a Tauri/TypeScript GUI launcher, VODKA translates console runtime calls and graphics pipelines directly to native Windows APIs:

* **PE Loader & HLE Runtime:** Maps the Xbox Series PE executable into memory and emulates Xbox Game Runtime (`xgameruntime`), async operations, persistent storage, DirectStorage, and filesystem APIs.
* **Direct3D 12 GPU Layer:** Recreates D3D12 resources, descriptor tables, and rendering pipelines on the host GPU with pre-cached shader pipelines to reduce traversal and cutscene stutter.
* **Shader Translation:** Translates AMD GCN / RDNA2 (`GFX10`) shaders into native Windows DXIL containers.
* **Performance & Visual Features:** Includes built-in toggles for NVIDIA DLSS, Frame Generation, Ray Reconstruction, ultrawide aspect-ratio patches, VRAM optimizations for 8 GB GPUs, and mod loading.
* **Desktop Launcher & CLI:** Ships with both a one-click GUI launcher (`vodka-launcher`) and a command-line runner (`vodka` / `larp`).

## Prerequisites & System Requirements

* **OS:** Windows 10 / Windows 11 (64-bit) with DirectX 12 Agility SDK / modern GPU drivers
* **GPU:** DirectX 12 Ultimate capable GPU (optimized primarily for NVIDIA RTX 20/30/40 series cards)
* **Game Files:** Requires your own legally obtained user-supplied title executable and data (no game files are included in this repository)

## Building from Source

### Build Dependencies
* [Rust toolchain](https://rustup.rs) (stable/nightly via `rustup`)
* [Node.js](https://nodejs.org) & npm/pnpm (for building the Tauri GUI launcher)
* Windows 10/11 SDK & LLVM/Clang (for shader/native components)

### Build Steps
```bash
# Clone the repository
git clone https://github.com/<YOUR-USERNAME>/<YOUR-REPO-NAME>.git
cd <YOUR-REPO-NAME>

# Build the CLI runtime (Rust workspace)
cargo build --release

# Build the GUI launcher (optional)
cd launcher
npm install
npm run tauri build
```

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)**—see the [LICENSE](LICENSE) file for details.
