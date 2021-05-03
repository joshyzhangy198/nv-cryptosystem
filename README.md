# nv-cryptosystem

A low-level framework optimizing hardware control, cryptographic implementations, and machine-type calculations using confidential computing APIs and specialized driver interfaces.

nv-cryptosystem provides a foundation for high-performance, secure operations by interfacing directly with hardware capabilities and leveraging confidential computing principles for cryptographic and system management tasks.

## Features

*   **Confidential Computing Integration:** Implements APIs and interfaces for managing secret data within confidential computing environments.
*   **Low-Level Hardware Control:** Provides specialized interfaces for system types and hardware register mapping (e.g., using `nv_pcfg_xve_regmap_h`).
*   **Cryptographic Core:** Contains robust implementations for key derivation, signing, unsealing, and handling various cryptographic primitives (HKDF, DSA extensions).
*   **Network & Driver Interfaces:** Includes specialized drivers and protocols for optimized hardware communication (e.g., NVBus, I2C algorithms) and networking binding.
*   **System State Management:** Manages critical system state structures, including memory concepts (page tables) and platform definitions.
*   **Data Persistence:** Offers interfaces for storage operations, including handling schemata and data reading/writing.
*   **Dynamic System Monitoring:** Includes utilities for runtime diagnostics and statistical calculations, as well as graphics rendering components for visualization of system or data flows.

## Setup

This framework necessitates targeting specific platform architectures and confidential computing SDKs to function correctly. Compilation typically requires linking against the confidential computing drivers and appropriate hardware access libraries.

Due to its low-level nature, specific build and installation procedures depend heavily on the target operating environment and hardware driver maturity. Configuration files are provided to guide core operational settings.

**Configuration Files:**

*   `wiki_guide.yaml`: Operational guide and high-level architecture documentation.
*   `deployment.yaml`: Specifications for deploying the system on target hardware.
*   `faz.yaml`: Specific configuration details for system parameters.
*   `judge_prompt_template.yaml`: Templates for structured input and processing logic utilized by the cryptographic or evaluation logic within the system.

## Core Modules Overview

The repository is structured around core system concerns and functional interfaces:

### 🛡️ Core Cryptography & Systems (`src/core`)
This section houses the mathematical and security primitives upon which the entire framework relies.
*   `hkdf_implementation.c`, `sign_all.c`, `unseal.c`: Implementations for key derivation, signing, and unsealing operations.
*   `page_tables.c`: Management utilities for system memory and address mapping.
*   `nvtypes.h`: Centralized definitions for NVIDIA/System types and constants.
*   `confidential_compute_api.h`: The header defining interactions with Confidential Computing APIs.
*   `posix.c`, `mode_manager.c`: Core interactions governing system operation and process environments.
*   `som_implementation.c`: Implementation layers relating to System-on-Chip features.

### 🌐 Network & Driver Interfaces (`src/network`)
Interfaces handling hardware communication and data transport.
*   `wmbus_driver_definitions.c`, `wmbus_aes.c`: Driver definitions and core encryption methods for specific bus communication (e.g., WMBus integration).
*   `nvswitch_i2c_algo.c`: Specialized algorithms for managing NV/I2C device protocols.
*   `curl_bindings.h`: Bindings for external communication interfaces.

### 📈 Metrics & Diagnostics (`src/utils`, `src/core`)
Tools designed for operational measurement and system awareness.
*   `runtime_diagnostic.c`: Framework for gathering real-time diagnostic information.
*   `gcd_calculation.c`, `rand48.c`: General utility math functions, including GCD and random number generation.
*   `trace.h`: Structures and definitions for system tracing.

### 📊 Graphics & Visualization (`src/graphics`)
Components for rendering and display of system state or data.
*   `doom_graphics.c`: Low-level graphics routines.
*   `fastchart_contour_render_to_image.c`: Algorithms for rendering complex, contour-based data into image formats.

### 💾 Data Persistence (`src/db`)
Modules handling structured data interaction and schema adherence.
*   `storage_api.h`: API for data storage operations.
*   `storage_read_gcs.c`: Implementation for reading data from external storage systems.
*   `arjsv_schema.c`: Handling and validation related to data schemas.