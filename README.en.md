# Android Proxy App Handoff Notes

This repository contains preparation notes, runtime call relationships, and handoff guidance for a self-built Android proxy app. It is intended to help another assistant understand the overall architecture and continue the design or implementation.

## Files

- `自编安卓代理应用-助手交接清单.txt`: The complete handoff version for an assistant, covering architecture, server preparation, node screening, app calls, rule mode, fail-closed account protection, updates, releases, and acceptance checks.
- `自编安卓代理应用-准备与调用清单.txt`: A concise version for quickly reviewing what needs to be prepared and what is actually called at runtime.
- `自编安卓代理应用-创建应用与空壳版.txt`: How to create the app from scratch, including project layout, modules, manifest, core integration, build and signing, device acceptance checks, an empty-shell variant activated by a dedicated access key, and additional drawbacks.

## How to Use

Read the assistant handoff notes first, then replace the placeholders with your own account, server, and node conditions. These notes describe the method and structure only; they do not provide ready-to-use nodes or credentials.

## Sanitization

The repository has been sanitized. It does not contain personal accounts, email addresses, personal domains, server addresses, node endpoints, exit addresses, passwords, tokens, or keys. In a real deployment, sensitive information should stay in your own secure storage and private server files, and must not be committed to the repository.
