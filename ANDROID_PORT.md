# Android Port — Engineering Plan

## Goal

Build a maintainable Android application that brings Aider's code-editing workflow to phones and tablets. Preserve the upstream Python CLI and keep Android-specific code isolated so upstream changes remain easy to integrate.

This document is an initial implementation plan, not a claim that Android compatibility has already been achieved.

## What the first Android release should do

1. Open a local project directory selected through Android's Storage Access Framework.
2. Start a conversation with a configured model provider.
3. Build and submit relevant project context to the Aider editing engine.
4. Preview proposed file changes as diffs and require explicit user approval before applying them.
5. Run Git status, diff, commit, and revert workflows with clear confirmation for destructive actions.
6. Keep provider credentials in Android-backed secure storage; never write keys into project files or logs.

## Proposed architecture

- **Android UI:** Kotlin + Jetpack Compose. Navigation, project picker, chat, model settings, diff review, and operation history.
- **Platform boundary:** Android services for document access, secure preferences, lifecycle, notifications, and process management. Use the Storage Access Framework rather than assuming unrestricted filesystem paths.
- **Aider engine adapter:** A narrow interface between the UI and the engine. Keep model selection, prompt construction, repo-map/context generation, edit formats, and lint/test orchestration behind this boundary.
- **Runtime:** Decide between embedding Python in the APK and a separately managed local runtime only after a dependency/build spike. Do not make Termux a prerequisite for the consumer app.
- **Git:** Reuse Aider's existing Git behavior where feasible; make Android-specific filesystem and permission handling explicit.
- **Security:** Treat model output and shell commands as untrusted. No command execution without a visible approval step; scope file access to the selected project.

## Compatibility risks to investigate first

The upstream project is a Python console application. Its current package metadata declares Python >=3.10,<3.15; the pinned dependency set includes native or platform-sensitive components such as tree-sitter language packages, SciPy/NumPy, sounddevice, and psutil. A desktop-compatible dependency list is not proof of an Android/ARM build.

The first technical spike must establish:
- which runtime approach can be packaged and launched on supported Android ABIs;
- which dependencies install from wheels and which require patches or replacements;
- whether repo-map generation and core edit workflows run without unsupported OS APIs;
- how Android document-provider URIs map safely to engine file operations;
- whether Git can operate on the selected project tree without escaping its granted scope.

## Delivery sequence

### Phase 0 — Feasibility (first)
- Inventory imports and native dependencies used by the minimum chat/edit path.
- Prototype a minimal Android app that starts the selected Python runtime.
- Run a smoke test that loads Aider, reads a tiny repository, requests a no-op/edit, and produces a diff.
- Record every dependency blocker before choosing the runtime architecture.

### Phase 1 — Android foundation
- Add an isolated Android application module.
- Implement project selection and a read-only file tree.
- Add a runtime/engine interface and diagnostic screen.
- Add tests for URI-to-file access and project-scope enforcement.

### Phase 2 — First useful workflow
- Configure one model provider without hard-coding credentials.
- Implement chat streaming, context selection, diff preview, and explicit apply/reject.
- Add cancellation, timeout, and process recovery behavior.

### Phase 3 — Developer workflows
- Git status/diff/commit, lint and test execution with confirmation.
- Repo map performance, large-project handling, and offline/error states.
- Add more model providers and optional local-model support where practical.

### Phase 4 — Release hardening
- ABI/device matrix, automated tests, APK/AAB builds, permissions review, privacy review, and reproducible release process.

## Definition of done for the first milestone

A debug build installs on a physical Android device, opens a user-selected test project, invokes the engine through the chosen runtime, displays a generated diff, and applies the change only after the user approves it. Tests cover denied permissions, cancelled operations, and attempts to access files outside the selected project.

## Project boundaries

- Keep upstream Aider behavior changes separate from Android integration.
- Do not silently remove upstream dependencies or alter desktop behavior to make an Android build pass.
- Keep Android-specific patches documented and narrowly scoped.
- Do not publish a release or open an upstream pull request until the build and device-test evidence is available.