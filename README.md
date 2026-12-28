# Ming-3.0-tts-0.5B, converted

A small voice model that reads English and Chinese aloud. inclusionAI (Ant Group) made it. It hasn't been trained any further here: it's only been converted, so it takes less room and less memory.

The files are under [Releases](../../releases):

- `ming-0.5b-q8_0.gguf`, 1.13 GB: the better one.
- `ming-0.5b-q4_0.gguf`, 0.72 GB: the same voice in less space, for a computer that's short of memory.

They only work in an app that's made to read them.

## What's been changed

The numbers in the model were rounded to 8 and 4 bits and put in one file. The part that copies a voice from a recording has been left out.

## Where it comes from

The original is [Ming-3.0-tts-0.5B](https://huggingface.co/inclusionAI/Ming-3.0-tts-0.5B) by inclusionAI, version ffd36ab, under the MIT licence. That licence is in `LICENSE-Ming.txt`.

It's built on [Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B), copyright 2024 Alibaba Cloud, under the Apache License, Version 2.0. That licence is in `LICENSE-Qwen2.5.txt`.

The makers ask that nobody uses it to imitate a real person without their consent, or to deceive anyone, and that speech made with it is labelled where it could be taken for a real recording.

## To check a download (SHA-256)

```
767a433fd835e1720d4a3eeb083d1f2bf1c471861ec1db4a75a8c60f609c019b  ming-0.5b-q8_0.gguf
0deeccf51c526081cf416f2bbc320526752b81c98655c99584411ccd045173be  ming-0.5b-q4_0.gguf
```
