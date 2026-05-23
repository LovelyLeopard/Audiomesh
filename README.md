# Audiomesh

## About
A peer-to-peer communication tool that encodes messages into audio signals and transfers them over a direct wireless link. The message *is* the sound — to anyone who intercepts it, it's just noise.

## How It Works
1. A message (text or image) is converted to binary
2. Binary data is encoded into audio using FSK (Frequency Shift Keying) — 0s and 1s become distinct audio tones
3. The resulting `.wav` file is transferred to another device over a custom protocol
4. The receiver decodes the audio back to the original message

The encoding is inspired by how dial-up modems and SSTV (Slow Scan Television) work — data has always been transferable as sound.

## Architecture

```
audiomesh/
├── core/
│   ├── encoder.py       # text/image → .wav via FSK
│   ├── decoder.py       # .wav → text/image
│   └── protocol.py      # custom packet framing
├── network/
│   ├── sender.py        # transmit encoded audio over network
│   └── receiver.py      # listen for incoming transmissions
├── gui/
│   └── app.py           # PyQt5 interface
├── assets/              # test images and sounds
├── tests/
└── main.py
```

## Roadmap
- [x] Project structure
- [ ] FSK encoder — text to audio
- [ ] FSK decoder — audio to text
- [ ] Image encoding support
- [ ] Custom TCP protocol for file transfer
- [ ] Ad-hoc WiFi support (no router)
- [ ] PyQt5 GUI

## Stack
- Python 3
- numpy / scipy — signal generation and processing
- Pillow — image handling
- PyDub — audio export
- PyQt5 — GUI

## Status
Under Development
