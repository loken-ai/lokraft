# lokraft

The desktop client for [loken](https://github.com/loken-ai/loken): a chat window, and a studio for images, audio and video.  
lokraft holds no model.
It sends every request to the loken server you name, so it runs on a laptop while the models run on the machine with the cards.

![Chat: a conversation mid-answer, the first reply with its timing, the second still streaming](docs/img/lokraft-chat.png)

## Quick start

```sh
cargo build --release
target/release/lokraft --server http://localhost:11435
```

Linux needs the ALSA headers, `libasound2-dev`, for the audio output.
[Install](https://loken-ai.github.io/lokraft/install/) gives the packages of each system.

## State

lokraft builds from source and publishes no prebuilt archive.  
The continuous integration builds and tests it on Linux.

## Documentation

| Page | What it covers |
|---|---|
| [Overview](https://loken-ai.github.io/lokraft/overview/) | what lokraft does, view by view |
| [Install](https://loken-ai.github.io/lokraft/install/) and [First run](https://loken-ai.github.io/lokraft/first-run/) | from the source to a first answer |
| [Concepts](https://loken-ai.github.io/lokraft/concepts/) | client and server, chosen model and Auto, connections |
| [Guides](https://loken-ai.github.io/lokraft/chat/) | 1 page per task: chat, Auto, images, audio, video, models, terminal, log, server configuration |
| [Reference](https://loken-ai.github.io/lokraft/settings/) | settings, Studio kinds, keyboard, command line, configuration file, server routes |

What each machine of a cluster is doing lives in [lokpit](https://github.com/loken-ai/lokpit).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

MIT OR Apache-2.0, at your option.
