# music-api-js

> 日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

JavaScript/Deno WebAPI for [MUSICAPI.ORG](https://sunoapi.org/).

## Features
- Generate music with lyrics or as instrumental
- Supports custom prompts, styles, and titles
- Provides a simple web interface for generating music

## Requirements
- [Deno](https://deno.com/) runtime

## Usage
Set your APIKEY of [MUSICAPI.ORG](https://sunoapi.org/) and your CALLBACKBASE:
```
APIKEY=nnnn
CALLBACKBASE=https://xxxx.xxxx.xxxx
```

Start the server with Deno:
```sh
deno serve -A --port=7001 --host="[::]" server.js
```

## Data / API
This project uses the [MUSICAPI.ORG](https://sunoapi.org/) API to generate music.

## License
MIT License — see [LICENSE](LICENSE).

## Preserved Notes
- JavaScript/Deno WebAPI for [MUSICAPI.ORG](https://sunoapi.org/)
## usage
set your APIKEY of [MUSICAPI.ORG](https://sunoapi.org/), and your CALLBACKBASE
start with [Deno](https://deno.com/)

## License
This project is licensed under the [MIT License](LICENSE).
