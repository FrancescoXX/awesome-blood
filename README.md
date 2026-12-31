<div align="center">
  <h1>
    <img src="assets/banner.svg" alt="Awesome Blood" width="100%">
  </h1>

  <p>A curated list of awesome projects, libraries, tools and resources for the <a href="https://github.com/anomalyco/blood">Blood programming language</a> by Anomaly.</p>

  <p>
    <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
    <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs welcome"></a>
    <a href="https://github.com/anomalyco/blood/releases"><img src="https://img.shields.io/github/v/release/anomalyco/blood?label=Blood&amp;color=b5122f" alt="Latest Blood release"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC0-lightgrey.svg" alt="License: CC0"></a>
  </p>
</div>

Blood is a general-purpose programming language that compiles to native code and WebAssembly. It features compile-time ownership checks without a garbage collector, typed effects and structured concurrency.

> [!NOTE]
> Blood is early pre-alpha and changes quickly, with no backward compatibility before 1.0. Some resources were written for earlier versions.
>
> This is an unofficial community list, not affiliated with Anomaly.

## Contents

- [Official](#official)
- [Learning](#learning)
- [Projects](#projects)
- [Libraries](#libraries)
- [Tools](#tools)
- [Videos](#videos)

## Official

- [Blood](https://github.com/anomalyco/blood) - Official repository of Anomaly's general-purpose language, which compiles to native code and WebAssembly.
- [Blood website](https://blood-lang.org/) - Official website with an overview of the language and its features.
- [Releases](https://github.com/anomalyco/blood/releases) - Official compiler releases and downloads.
- [Changelog](https://blood-lang.org/changelog.html) - History of changes to the language and its toolchain.
- [Blood Discord](https://discord.gg/blood-lang) - Community Discord server linked from the official website.
- [Blood Benchmarks](https://github.com/anomalyco/blood-benchmarks) - Anomaly's reproducible benchmark suite comparing Blood with Rust, C, C++, Go and Rattle.

## Learning

- [Blood Guides](https://github.com/anomalyco/blood/blob/dev/docs/guide/README.md) - Reference guides covering syntax, ownership, effects, packages, concurrency and testing.
- [Examples](https://github.com/anomalyco/blood/blob/dev/examples/README.md) - Small official programs, ordered from the simplest starters.
- [rust-to-blood](https://github.com/FrancescoXX/rust-to-blood) - Rosetta Stone for Rust developers with 12 side-by-side examples and benchmarks, tested on Blood v0.0.25.
- [Blood Playground](https://github.com/davidamunga/blood-playground) - Hands-on lessons with commented code and tests, ending in a command-line capstone project.
- [Blood Playbook](https://github.com/umeramin-durrani/blood-playbook) - Unofficial plain English tutorials and templates, with checks of the claims made at launch.
- [What Is the Blood Programming Language?](https://www.abdulqudoos.dev/blog/what-is-blood-programming-language) - Beginner's introduction to how Blood works, how to install it and whether to learn it now.
- [Blood: the new programming language from the OpenCode team](https://szyosip.com/blog/blood-programming-language) - Overview of Blood, its performance and its setup.
- [Blood for coding agents](https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md) - Official instructions that help coding agents write Blood.
- [Everyday scripts for beginners](https://github.com/drunk-kraken/everyday-scripts-for-beginners?utm_source=francescoxx-awesome-blood&utm_medium=awesome-list&utm_campaign=blood-ene&utm_content=sub-04) - Beginner script templates for everyday tasks such as renaming photos, organizing downloads and counting words, checked with Blood 0.0.28.

## Projects

- [Blood Apps](https://github.com/anomalyco/blood/tree/dev/apps) - Official command-line tools written in Blood, including search, file finding and CSV utilities.
- [Drawcula](https://github.com/FrancescoXX/drawcula) - Turns code snippets into animated videos and renders scenes written in Blood to WebAssembly.
- [Transfuse](https://github.com/s-kris/transfuse) - API client for macOS, Windows and Linux that imports Postman and Bruno collections.
- [bloodmotion](https://github.com/bikinmotion/bloodmotion) - Renders HTML, CSS and SVG animations to video or GIF from the command line without a browser.
- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) - LLM inference engine written in Blood for Apple Metal and NVIDIA CUDA.
- [Blood Discord Bot](https://github.com/anomalyco/blood-discord-bot) - MCP server for the Discord REST API, written in Blood.

## Libraries

- [Standard Library](https://github.com/anomalyco/blood/tree/dev/std) - Official standard library with collections, text processing, networking services and more.
- [First-party Packages](https://github.com/anomalyco/blood/tree/dev/pkg) - Official packages for databases, networking, data formats, user interfaces and more.
- [Blood UI](https://github.com/anomalyco/blood/tree/dev/pkg/ui) - Official library for native, GPU-rendered user interfaces.
- [blood-web](https://github.com/anomalyco/blood-web) - Experimental official web framework for static generation, server rendering and interactive apps.
- [batatui](https://github.com/orhun/batatui) - Experimental port of the Ratatui terminal user interface library to Blood.
- [Blood Native](https://github.com/erkamyaman/blood-native) - Build iOS and Android apps with screens, gestures, logic and tests written in Blood.
- [blood-aws](https://github.com/guizmaii-opensource/blood-aws) - Unofficial AWS SDK with clients generated from AWS Smithy models.
- [Restate SDK for Blood](https://github.com/MohamedBassem/restate-sdk-blood) - Write Restate services, virtual objects and workflows in Blood.
- [blood-contrib](https://github.com/yuseferi/blood-contrib) - Collection of community packages that accepts outside pull requests.

## Tools

- [Editor Support](https://github.com/anomalyco/blood/blob/dev/editors/README.md) - Official syntax highlighting and editor setup for VS Code, Zed, Neovim and Sublime Text.
- [ij-blood](https://github.com/jonnyzzz/ij-blood) - Unofficial Blood plugin for IntelliJ IDEA, Android Studio and other IntelliJ-based IDEs.
- [blood-zed](https://github.com/WillCraig/blood-zed) - Community Zed extension with syntax highlighting, language server support, tasks and runnable tests.
- [bloodfmt](https://github.com/devalade/bloodfmt) - Source formatter written in Blood that fixes indentation and spacing.
- [Blood Scanner](https://github.com/hashgraph-online/blood-scanner) - Static analysis CLI and GitHub Action that checks Blood projects for supply chain risks.
- [Cells](https://github.com/R3DIANCE/cells) - Searchable index of Blood packages collected from Git tags.
- [Blood Bank](https://github.com/consolelabs/bloodbank) - Directory of Blood packages showing whether each one installs and type-checks.

## Videos

- [I tried Blood, the new programming language, as a Rust developer](https://youtu.be/5e0Uw1mBAN8) - Francesco Ciulla's live stream comparing Blood and Rust, porting a Rust example and building a small CLI project.
- [Blood Programming Language for Agents in 6 Minutes](https://www.youtube.com/watch?v=tF1XM_RmHCI) - Developers Digest installs Blood, reruns a benchmark and explains its main features.
- [Blood: New Programming Language Dropped And Devs Went Crazy](https://www.youtube.com/watch?v=ZO3CJeL6JRo) - Lustoykov gives an introduction to Blood and its design for AI agents.
- [Blood programming language explained: needs, provide and @derive](https://www.youtube.com/watch?v=HUYnB9BWNUA) - TURYON Signals explains services and compile-time code generation.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.
