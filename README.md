# 自编安卓代理应用交接清单 / Android Proxy App Handoff Notes

> 这是一套脱敏的架构、创建和交接说明，并附一个没有任何内置资源的空壳应用。  
> Sanitized architecture, app-creation, and handoff notes, with an empty-shell app that contains no bundled resources.

## 一键打开 / Quick Open

### [📘 打开助手交接清单 / Open Assistant Handoff](<自编安卓代理应用-助手交接清单.txt>)

### [🛠️ 打开创建应用与空壳版 / Open App Creation and Empty-Shell Guide](<自编安卓代理应用-创建应用与空壳版.txt>)

- [📋 打开简明准备与调用清单 / Open Concise Preparation and Runtime Calls](<自编安卓代理应用-准备与调用清单.txt>)
- [📱 下载空壳应用 / Download Empty-Shell App](empty-shell-proxy.apk)
- [💾 下载空壳应用源码 / Download Empty-Shell Source](empty-shell-proxy-source.zip)
- [🌐 English-only introduction](README.en.md)

## 这是什么 / What This Is

这个仓库整理了一套自编安卓代理应用的准备事项、实际调用关系、从零创建步骤和交接说明，方便另一位助手理解整体架构，并在此基础上继续设计或实现。

This repository contains preparation notes, runtime call relationships, from-scratch app-creation steps, and handoff guidance for a self-built Android proxy app. It is intended to help another assistant understand the architecture and continue the design or implementation.

## 空壳应用 / Empty-Shell App

`empty-shell-proxy.apk` 只是空壳。它不内置配置服务器、节点入口、节点出口、节点配置、账号、访问钥匙、设备令牌或更新源。

`empty-shell-proxy.apk` is only an empty shell. It contains no config server, node endpoint, exit address, node configuration, account, access key, device token, or update source.

第一次打开时，用户输入自己的配置服务器地址和专属访问钥匙。应用用钥匙兑换这台设备自己的令牌，再拉取该钥匙有权查看的配置。没有自己的服务器和钥匙时，空壳不能连接。

At first launch, the user enters their own config-server address and dedicated access key. The app exchanges the key for a per-device token, then fetches only the configurations that key is allowed to see. Without your own server and key, the shell cannot connect.

安装包 SHA-256（指纹算法）：`a8a0f3d95d4150583faefe052ce8078b5ffcf6fce151fc647abc7abe53cbc2d2`

APK SHA-256: `a8a0f3d95d4150583faefe052ce8078b5ffcf6fce151fc647abc7abe53cbc2d2`

源码包不含签名钥匙、私人密码和 libbox（安卓内核库）二进制文件。重新构建前，请按源码包内说明从官方渠道取得 libbox（安卓内核库），并使用自己的签名钥匙。

The source archive contains no signing key, private password, or libbox binary. Before rebuilding, obtain libbox from its official source as described in the archive and use your own signing key.

## 文件说明 / Files

- `自编安卓代理应用-助手交接清单.txt`：给助手看的完整交接版，包含架构、服务器准备、节点筛选、应用调用、规则模式、故障阻断、更新发布和验收要点。  
  Complete assistant handoff covering architecture, server preparation, node screening, app calls, rule mode, fail-closed account protection, updates, releases, and acceptance checks.
- `自编安卓代理应用-创建应用与空壳版.txt`：从零创建应用的工程、模块、清单文件、内核接入、构建签名和真机验收；包含不内置节点资源、靠专属访问钥匙激活的空壳版，以及弊端补充。  
  How to create the app from scratch, including project layout, modules, manifest, core integration, build and signing, device acceptance checks, an empty-shell variant activated by a dedicated access key, and additional drawbacks.
- `自编安卓代理应用-准备与调用清单.txt`：简明版，适合快速查看需要准备什么、实际调用什么。  
  Concise version for quickly reviewing what needs to be prepared and what is actually called at runtime.
- `empty-shell-proxy.apk`：无内置资源的空壳应用安装包。  
  Empty-shell Android app package with no bundled resources.
- `empty-shell-proxy-source.zip`：空壳应用源码包。  
  Empty-shell app source archive.

## 使用方式 / How to Use

先打开助手交接清单，再看创建应用与空壳版，最后按自己的账号、服务器和节点条件替换占位内容。清单只描述方法和结构，不提供可直接使用的节点或凭据。

Open the assistant handoff first, then the app-creation and empty-shell guide. Replace the placeholders with your own account, server, and node conditions. These notes describe the method and structure only; they do not provide ready-to-use nodes or credentials.

## 脱敏说明 / Sanitization

仓库内容已经脱敏，不包含个人账号、邮箱、个人域名、服务器地址、节点入口、出口地址、密码、令牌或密钥。实际部署时，敏感信息应只保存在自己的安全存储和服务器私有文件中，不要提交到仓库。

The repository has been sanitized. It does not contain personal accounts, email addresses, personal domains, server addresses, node endpoints, exit addresses, passwords, tokens, or keys. In a real deployment, sensitive information should stay in your own secure storage and private server files, and must not be committed to the repository.
