<h1 align="center">Emulator</h1>

<p align="center">
  Software engineer, writing software since 2005. I also make music.<br>
  Mostly Rust and TypeScript these days, and since 2026 I build by directing AI agents instead of typing code.
</p>

<p align="center">
  <a href="https://leetcode.com/Emulator000/"><img alt="LeetCode" src="https://img.shields.io/badge/LeetCode-1D1C22?style=flat-square&logo=leetcode&logoColor=white"></a>
  <a href="https://www.codewars.com/users/Emulator000"><img alt="Codewars" src="https://img.shields.io/badge/Codewars-1D1C22?style=flat-square&logo=codewars&logoColor=white"></a>
  <a href="https://www.hackerrank.com/Emulator"><img alt="HackerRank" src="https://img.shields.io/badge/HackerRank-1D1C22?style=flat-square&logo=hackerrank&logoColor=white"></a>
  <a href="https://github.com/Emulator000?tab=followers"><img alt="Followers" src="https://img.shields.io/github/followers/Emulator000?style=flat-square&label=Followers&color=1D1C22"></a>
</p>

## About

- **20+ years of it.** I started at fifteen, taking other people's programs apart, and wrote my first C++ on Windows that same year. Then PHP and the Linux servers it ran on, Android apps in Java, and online stores.
- **Rust since 2017.** It has been my main language ever since, for services and libraries. Along the way came Elixir and Elm, eBPF in the Linux kernel, GraphQL, gRPC, and Kubernetes on Azure and Google Cloud.
- **AI since 2022.** I trained models locally in 2022 and had an AI chat in production by mid-2023. Today a lot of what I build has a model in it, and agents write my code.
- **Leading teams.** A good part of my time goes into code reviews, design decisions and helping other engineers work the same way.
- **Music.** I produce phonk, funk and hard dance in FL Studio, and I wrote my own VST3 plugins.

**Why "Emulator"?** The first program I ever opened up and changed was a PlayStation emulator, on a very old PC, before I had written a line of code of my own. The name stuck.

## What I'm building

| | |
|---|---|
| [**DriftEngine**](https://github.com/drftrun/driftengine) | A 3D engine for the web in strict TypeScript: WebGPU first and WebGL2 when it has to, with physics, animation, audio, rollback netcode and an editor. |
| [**DriftScript**](https://github.com/drftrun/driftscript) | A small, strict, hot-reloadable scripting language for 3D engines. |
| [**DriftEdit**](https://driftedit.app) | A free video editor that runs in a browser tab. Its AI models run on your own device: stems, voice cleanup and captions in 99 languages. |
| [**Drift Cut**](https://driftcut.app) | Turns a 3D model and a song into a vertical video that cuts on the kick drum, encoded in the browser up to 4K. |
| [**FruitAgent**](https://fruitagent.ai) | An agent that makes tracks in FL Studio from a request in plain words. One undo takes back everything it did. |
| [**Turnframe**](https://github.com/turnframe-rs/turnframe) | A Rust library for deterministic conversations: a small model reads each message, typed Rust code decides the next step. |
| [**Car Droid**](https://github.com/Emulator000/car-droid) | A free, open-source launcher that puts your phone's apps on the car's screen. |

## How I work with AI agents

I don't type code by hand anymore. Every change goes through the same steps, and I decide what ships.

```mermaid
flowchart LR
  spec["Spec<br/>what and why,<br/>what done looks like"] --> plan["Plan<br/>small steps,<br/>each with its test"]
  plan --> build["Implementation<br/>agents write the code<br/>and the tests"]
  build --> review["Review<br/>an agent first,<br/>then me"]
  review --> e2e["Scenarios<br/>end-to-end tests<br/>on the real build"]
  e2e --> gate["Feature gate<br/>merged isn't<br/>released"]
  gate --> ci["CI/CD<br/>same checks<br/>on every push"]
```

The same setup works for a whole team: shared skills for specs, plans and implementation phases, hybrid code reviews, unit tests written by agents, end-to-end scenarios, feature gates, CI/CD pipelines, and a local setup that's the same on every machine.

## What I work with

| | |
|---|---|
| **Languages** | ![Rust](https://img.shields.io/badge/Rust-1D1C22?style=flat-square&logo=rust&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-1D1C22?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-1D1C22?style=flat-square&logo=javascript&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-1D1C22?style=flat-square&logo=cplusplus&logoColor=white) ![C](https://img.shields.io/badge/C-1D1C22?style=flat-square&logo=c&logoColor=white) ![Python](https://img.shields.io/badge/Python-1D1C22?style=flat-square&logo=python&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-1D1C22?style=flat-square&logo=php&logoColor=white) ![Elixir](https://img.shields.io/badge/Elixir-1D1C22?style=flat-square&logo=elixir&logoColor=white) ![Elm](https://img.shields.io/badge/Elm-1D1C22?style=flat-square&logo=elm&logoColor=white) ![Java](https://img.shields.io/badge/Java-1D1C22?style=flat-square&logo=openjdk&logoColor=white) |
| **AI** | ![PyTorch](https://img.shields.io/badge/PyTorch-1D1C22?style=flat-square&logo=pytorch&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-1D1C22?style=flat-square&logo=huggingface&logoColor=white) ![WebAssembly](https://img.shields.io/badge/On--device%20models-1D1C22?style=flat-square&logo=webassembly&logoColor=white) ![Claude Code](https://img.shields.io/badge/Claude%20Code-1D1C22?style=flat-square&logo=claude&logoColor=white) ![Codex](https://img.shields.io/badge/Codex-1D1C22?style=flat-square) |
| **Web and apps** | ![WebGPU](https://img.shields.io/badge/WebGPU-1D1C22?style=flat-square&logo=webgpu&logoColor=white) ![React](https://img.shields.io/badge/React-1D1C22?style=flat-square&logo=react&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-1D1C22?style=flat-square&logo=nodedotjs&logoColor=white) ![Android](https://img.shields.io/badge/Android-1D1C22?style=flat-square&logo=android&logoColor=white) ![GraphQL](https://img.shields.io/badge/GraphQL-1D1C22?style=flat-square&logo=graphql&logoColor=white) ![Symfony](https://img.shields.io/badge/Symfony-1D1C22?style=flat-square&logo=symfony&logoColor=white) ![Magento](https://img.shields.io/badge/Magento-1D1C22?style=flat-square) ![WordPress](https://img.shields.io/badge/WordPress-1D1C22?style=flat-square&logo=wordpress&logoColor=white) |
| **Systems** | ![Linux](https://img.shields.io/badge/Linux-1D1C22?style=flat-square&logo=linux&logoColor=white) ![eBPF](https://img.shields.io/badge/eBPF-1D1C22?style=flat-square) ![Kubernetes](https://img.shields.io/badge/Kubernetes-1D1C22?style=flat-square&logo=kubernetes&logoColor=white) ![Google Cloud](https://img.shields.io/badge/Google%20Cloud-1D1C22?style=flat-square&logo=googlecloud&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-1D1C22?style=flat-square) ![Argo CD](https://img.shields.io/badge/Argo%20CD-1D1C22?style=flat-square&logo=argo&logoColor=white) ![gRPC](https://img.shields.io/badge/gRPC-1D1C22?style=flat-square) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-1D1C22?style=flat-square&logo=rabbitmq&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1D1C22?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-1D1C22?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-1D1C22?style=flat-square&logo=redis&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-1D1C22?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-1D1C22?style=flat-square&logo=githubactions&logoColor=white) |
| **Music and audio** | ![FL Studio](https://img.shields.io/badge/FL%20Studio-1D1C22?style=flat-square) ![VST3](https://img.shields.io/badge/VST3%20plugins-1D1C22?style=flat-square&logo=steinberg&logoColor=white) |

## Stats

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Emulator000&theme=nord_bright" alt="Contributions">
</p>
<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Emulator000&theme=nord_bright" alt="Stats" height="160">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Emulator000&theme=nord_bright" alt="Languages" height="160">
</p>
