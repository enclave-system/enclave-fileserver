# enclave-fileserver

> Enclave file server: encrypted storage served to the terminal server only (SMB3 with enforced encryption and signing).

**Status:** planned. Design is specified; implementation has not started yet.

## What it is

The file server. Phase 1 attaches an existing SMB share (SMB3 with enforced AES-256-GCM encryption and signing, reachable only from the terminal server, full-disk encryption). Phase 2 replaces it with a native Enclave file server.

enclave-fileserver is one component of **[Enclave](https://github.com/enclave-system)**, a high-security operating system ecosystem
in which sensitive data never leaves a sealed network. All Enclave systems are built on
[enclave-base](https://github.com/enclave-system/enclave-base): a hardened Linux kernel, Secure Boot with own keys,
a signed unified kernel image, a dm-verity protected read-only `/usr` and TPM-bound, integrity-protected encrypted state.

## Principles

- Data never leaves the enclave network.
- Everything is encrypted, at rest and in transit.
- No package manager, no login shell, no writable system on production devices.
- Fail closed: any integrity or policy violation powers the system off.
- User interfaces are multilingual (English and German first) and support dark and light mode.

## Branches

- `main`: stable, released state.
- `dev`: integration branch; feature branches merge here first.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

Apache License 2.0, see [LICENSE](LICENSE). Derivative works must keep the [NOTICE](NOTICE) file and credit Enclave as their origin.
