# 🛡️ The Storage Vault (v0.3.0 Architecture)

As of version 0.3.0, the Classic Mafia Draft App no longer relies on a volatile `store.json` file. Tournament state is now protected by a multi-layered cryptographic and mathematical failsafe system designed to prevent physical data theft, bit-rot, and power-loss corruption.

## 1. Hardware-Bound AES-256-GCM Encryption
To protect the Master Password hashes and hidden tournament deck, the payload is heavily encrypted before touching the disk.

* **The Fingerprint:** The AES key is not hardcoded. The `core/crypto.js` module extracts the host machine's physical MAC address, hostname, and CPU architecture, and hashes them into a 256-bit key. If a malicious actor copies the `/storage` folder to a USB drive and moves it to another PC, the decryption will mathematically fail.
* **Tamper-Proofing:** App utilizes the Galois/Counter Mode (GCM) of AES. This attaches a 16-byte authentication tag to the cipher. If a single byte of the saved data is altered in a hex editor, the server detects the tampering instantly on boot and rejects the payload.

## 2. WebAssembly Reed-Solomon Erasure Coding
Hard drives fail. To protect against corrupted sectors, the application uses a WebAssembly (WASM) engine to perform Reed-Solomon erasure coding without blocking the Node.js event loop.

* **The Shards:** The encrypted buffer is padded and split into **4 Data Shards**.
* **The Parity:** The WASM engine mathematically calculates **2 Parity Shards**.
* **Self-Healing:** All 6 shards are saved to the `/storage/` directory. If the server boots and discovers that up to 2 shards have been deleted or corrupted, it feeds the surviving shards back into the WASM engine. The engine calculates the missing bytes, reconstructs the perfect buffer, and seamlessly restores the tournament.

## 3. Atomic Disk Swaps
Standard `fs.writeFileSync` operations are vulnerable to power outages. If the server loses power exactly while writing, the file is destroyed. 
To completely neutralize this risk, `core/state.js` performs Atomic Writes:
1. It writes the new WASM shards to temporary files (`shard_X.tmp`).
2. It waits for the OS to confirm the disk operation was 100% successful.
3. It uses `fs.renameSync` to instantaneously swap the `.tmp` files into `.dat` files. 

## 4. The Legacy Upgrade Pipeline
To ensure tournament organizers do not lose their data when updating from v0.2.x to v0.3.0+, the server includes a dynamic `upgradeDataSchema()` interceptor. 
* On boot, if it detects an old plaintext `store.json`, it parses it.
* It patches in any missing objects (like new `SingleMode` settings) to match `DATA_SCHEMA_VERSION = 2`.
* It instantly encrypts, shards, and saves the upgraded data into the new `/storage` vault, before deleting the vulnerable legacy file.