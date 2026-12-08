<h1 align="center">Emulator</h1>

<p align="center">
  Software engineer, writing software since 2005. I also make music.<br>
  Mostly Rust and TypeScript these days, and since 2026 I build by directing AI agents instead of typing code.
</p>

<p align="center">
  <a href="https://leetcode.com/Emulator000/"><img alt="LeetCode" src="badges/leetcode.svg"></a>
  <a href="https://www.codewars.com/users/Emulator000"><img alt="Codewars" src="badges/codewars.svg"></a>
  <a href="https://www.hackerrank.com/Emulator"><img alt="HackerRank" src="badges/hackerrank.svg"></a>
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
| **Languages** | ![Rust](badges/rust.svg) ![TypeScript](badges/typescript.svg) ![JavaScript](badges/javascript.svg) ![C++](badges/cpp.svg) ![C](badges/c.svg) ![Python](badges/python.svg) ![PHP](badges/php.svg) ![Elixir](badges/elixir.svg) ![Elm](badges/elm.svg) ![Java](badges/java.svg) |
| **AI** | ![PyTorch](badges/pytorch.svg) ![Hugging Face](badges/hugging-face.svg) ![WebAssembly](badges/on-device-models.svg) ![Claude Code](badges/claude-code.svg) ![Codex](badges/codex.svg) |
| **Web and apps** | ![WebGPU](badges/webgpu.svg) ![React](badges/react.svg) ![Node.js](badges/node-js.svg) ![Android](badges/android.svg) ![GraphQL](badges/graphql.svg) ![Symfony](badges/symfony.svg) ![Magento](badges/magento.svg) ![WordPress](badges/wordpress.svg) |
| **Systems** | ![Linux](badges/linux.svg) ![eBPF](badges/ebpf.svg) ![Kubernetes](badges/kubernetes.svg) ![Google Cloud](badges/google-cloud.svg) ![Azure](badges/azure.svg) ![Argo CD](badges/argo-cd.svg) ![gRPC](badges/grpc.svg) ![RabbitMQ](badges/rabbitmq.svg) ![PostgreSQL](badges/postgresql.svg) ![MySQL](badges/mysql.svg) ![Redis](badges/redis.svg) ![Docker](badges/docker.svg) ![GitHub Actions](badges/github-actions.svg) |
| **Music and audio** | ![FL Studio](badges/fl-studio.svg) ![VST3](badges/vst3-plugins.svg) |

## Stats

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Emulator000&theme=nord_bright" alt="Contributions">
</p>
<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Emulator000&theme=nord_bright" alt="Stats" height="160">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Emulator000&theme=nord_bright" alt="Languages" height="160">
</p>
