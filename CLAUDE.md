# Mini-CA Project

## Project Structure

This is a Rust workspace project for a mini Certificate Authority (CA) implementation.

### Workspace Members

- **lib/** - Core library containing the CA functionality and shared code
- **cli/** - Command-line interface application for interacting with the CA
- **server/** - Server application for providing CA services over the network

### Build System

The project uses Cargo workspace with resolver version 2. All members share common workspace-level configurations defined in the root `Cargo.toml`.
