# Go Lab

My personal repository for learning **Go through projects, experiments, and notes**.

Rather than studying the language exclusively through isolated syntax exercises, I want to learn Go by building increasingly realistic programs and documenting the things that surprise me along the way.

This repository will probably be messy in places.

That is intentional.

It is a learning workspace rather than a polished library.

## Goals

I want to develop a practical understanding of:

- Go's type system;
- interfaces;
- slices and maps;
- pointers;
- error handling;
- goroutines;
- channels;
- `context.Context`;
- synchronization;
- networking;
- filesystem and I/O APIs;
- testing;
- profiling;
- memory behavior;
- project organization;
- idiomatic Go.

I'm especially interested in Go as a language for **backend, networking, infrastructure, distributed systems, and cloud-native software**.

## Repository Structure

```text
go-lab/
├── notes/
│   ├── language/
│   ├── concurrency/
│   ├── networking/
│   ├── runtime/
│   └── patterns/
│
├── exercises/
│
├── experiments/
│
└── projects/
    ├── cli/
    ├── worker-pool/
    ├── concurrent-crawler/
    └── ...
```

The exact structure will evolve as I learn.

# Learning Through Projects

I prefer projects that force several language concepts to interact.

For example, instead of creating many isolated exercises about goroutines and channels, I might build a concurrent web crawler.

That raises questions such as:

- How should concurrent work be bounded?
- How should workers communicate?
- How is cancellation propagated?
- How should errors be collected?
- How do I prevent goroutine leaks?
- When should I use channels versus synchronization primitives?
- How should shared state be protected?

The project provides context for understanding the language feature.

# Notes

The notes/ directory contains explanations written primarily for my future self.

They may include:

- concepts I initially misunderstood;
- comparisons with Java or other languages I know;
- interesting implementation details;
- language design decisions;
- small experiments;
- debugging notes;
- performance observations.

These notes should not be treated as official Go documentation.

They are part of my learning process.

# Projects

Projects will gradually increase in complexity.

Possible projects include:

## CLI tools

Useful for learning:

- packages;
- file I/O;
- command-line interfaces;
- testing;
- project structure.

## Concurrent worker pool

Useful for exploring:

- goroutines;
- channels;
- bounded concurrency;
- cancellation;
- synchronization.

## Concurrent crawler

Useful for exploring:

- HTTP;
- goroutines;
- synchronization;
- rate limiting;
- queues;
- context cancellation.

## TCP server

Useful for exploring:

- sockets;
- network I/O;
- concurrency;
- protocol design;
- graceful shutdown.

# Comparisons With Java

Because I currently work heavily with Java, some notes may compare Go concepts with their Java equivalents.

For example:

```text
Java                       Go
------------------------------------------------
Thread / Executor          goroutine
BlockingQueue              channel
Exception                  explicit error value
class-based polymorphism   interfaces
GC-managed heap            GC-managed heap
```

These comparisons are learning tools rather than claims that the concepts are identical.

Differences are often more interesting than similarities.

# Philosophy

The goal of this repository is not:

> Finish a Go course.

The goal is:

> Become comfortable enough with Go that the language stops being the main difficulty when I want to build something with it.

That means writing code, making mistakes, revisiting old implementations, and occasionally replacing something once I understand a more idiomatic approach.
