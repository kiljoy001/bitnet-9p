# bitnet-9p

A 9P file server that exposes a 1-bit BitNet language model as a MUD narrator.
Each 9P connection gets its own file tree, world state, stream buffer and
`llama_context`; the model itself is loaded once and shared read-only. Written
in C against plan9port's `lib9p` and `bitnet.cpp`'s llama bindings.

## What it does

The server publishes one file per session (`bitnet9p.c`):

| File | Mode | Purpose |
| --- | --- | --- |
| `/info` | read | engine and session status |
| `/ctl` | write | `sys <text>`, `temp <f>`, `top_p <f>`, `top_k <int>`, `rep <f>`, `max <n>`, `seed <n>`, `reset` |
| `/world` | read/write | pinned world state, prepended to every prompt (16 KiB limit) |
| `/prompt` | write | player action; writing it blocks until generation completes (8 KiB limit) |
| `/stream` | read | narration text, readable from any offset |

`narrator.c` wraps the llama.cpp decode loop. It keeps a separate
`llama_context` and sampler chain per session, resolves the `<|eot_id|>` turn
separator by name because the target GGUF lacks `tokenizer.ggml.eot_token_id`,
and grows the stream buffer in 4 KiB chunks. The code comments name
BitNet-b1.58-2B-4T as the reference model.

`narrate.c` is a single-connection client used for testing and as a model for a
MUD: write `/world`, write `/prompt`, read `/stream`. `narrate-voice` is a
Python 3 client that does the same and speaks each completed sentence using
Piper (preferred) or `espeak-ng`, with playback through `aplay`.

`INTENT.md` is a design document for a companion intent classifier exposed as
`/intent/*` files; it is not implemented in this repository.

## Layout

- `bitnet9p.c` - 9P server, session handling, file operations, accept loop.
- `narrator.c`, `narrator.h` - model loading, per-session contexts, sampling.
- `narrate.c` - C test/demo client.
- `narrate-voice` - executable Python 3 client with speech output.
- `Makefile` - builds `bitnet9p` and `narrate`.
- `INTENT.md` - intent-schema design notes.

## Requirements

- plan9port built with `lib9p` and `lib9pclient` (default expected at
  `$HOME/Repo/plan9port`).
- bitnet.cpp built with its bundled llama.cpp, providing `libllama`, `libggml`,
  `libggml-base` and `libggml-cpu` (default expected at `$HOME/Repo/bitnet.cpp`).
- A 1-bit BitNet GGUF model file.
- For `narrate-voice`: Python 3, and either Piper installed at
  `~/.piper-venv/bin/python` with a voice under
  `~/.local/share/piper-voices/` or `espeak-ng`, plus `aplay` for playback.

The 9P layer and the inference layer are compiled separately because
plan9port's headers redefine much of libc, then linked together.

## Build / Run

Override the dependency paths if they live elsewhere:

```sh
make PLAN9=/path/to/plan9port BITNET=/path/to/bitnet.cpp
```

This produces `bitnet9p` and `narrate`. Start the server with a model:

```sh
./bitnet9p -m model.gguf [-a 'tcp!*!5647'] [-t threads] [-c ctx] [-D]
```

`-m` is required. The listen address defaults to `tcp!*!5647`, thread count to
4 and context window to 512 tokens. `-D` enables 9P protocol tracing by
incrementing lib9p's `chatty9p` counter.

Send one action through the C client:

```sh
./narrate -a 'tcp!127.0.0.1!5647' -w world.txt look around
```

Or with speech:

```sh
./narrate-voice -a 127.0.0.1:5647 -w world.txt "examine the terminal"
```

`narrate-voice` options: `-q/--quiet` (text only), `-v/--voice` (Piper `.onnx`
path), `-r/--rate`, `-s/--sys`, `-n/--max-tokens`, `-t/--temp`.

## Tests

None. The Makefile has only `all` and `clean` targets and the repository
contains no test files.

## Status / Notes

- Speech recognition is not part of the code; `INTENT.md` describes the planned
  Whisper-to-classifier pipeline, while `narrate-voice` takes typed text.
- `narrate-voice` assumes Piper's Python environment and voice file at fixed
  paths under the home directory.
- There is no license file in the repository.
