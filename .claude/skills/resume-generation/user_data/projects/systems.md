# PROJECTS — SYSTEMS / SECURITY / LOW-LEVEL
# LLM INPUT FILE — DO NOT SUMMARIZE OR PARAPHRASE THIS FILE
# Read `_index.md` for HOW TO READ, PROJECT GROUPS, and role slices.

---

### PROJECT: Hashassin Password Cracking Suite
**ROLE_SIGNAL:** systems, security, rust, cli
**GitHub:** https://github.com/Karthik-MP/Password-Generator-Using-Rust

**tech_stack:**
Rust, Cargo, CLI, TCP, md5, sha256, sha3_512, scrypt

**description:**
- Rust-based CLI for password generation, hash creation, and dump utilities with configurable algorithms and multithreading
- Rainbow table generation and cracking workflows with deterministic file formats for hashes and tables
- TCP client-server system to upload rainbow tables and crack hash files remotely

**metrics:**
- Supports multi-threaded password generation and cracking
- Uploads and reuses rainbow tables for remote cracking sessions
- Implements structured binary formats for hash and rainbow outputs

**GROUP:** none
