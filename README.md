# Rattle learning examples

Examples, exercises and a cheat sheet for learning Rattle, a programming language with machine-checked proofs.

> **Unofficial.** Not affiliated with or endorsed by Anthropic. The names Rattle and Anthropic are used only to say what these examples are about.

> **Experimental.** Rattle is a research preview. Its authors say that it is not maintained and not meant for production use, and that its contract syntax may change.

> **Not compiled.** We have not compiled or run anything in this collection. Example files come from the official repository, and are changed only as `ATTRIBUTION.md` says. The build files, exercises and solutions are ours. Expect to fix things.

## What is here

| Folder | Content |
|---|---|
| `examples/beginner` | Ordinary programs in the Rust dialect |
| `examples/intermediate` | Contracts, specifications and proofs |
| `examples/advanced` | Async, macros, assembly, SIMD, IO claims, proofs by hand, type theory |
| `exercises` | Tasks with hints, by level |
| `solutions` | One answer for each |
| `CHEATSHEET.md` | Syntax on one page |
| `LINKS.md` | Official documents and where to start |

Each level ends with a project: `settings_parser`, then `sift`, then `vectors`.

## Trying it

You need x86-64 Linux, and the official repository, which explains how to build the compiler from source. That takes a while. These steps follow its documentation, but we have not tried them.

1. Clone the official repository into a folder beside this one, and check out commit `3237c1496bb7566637d2bacf51c67d8c984d4e56`.
2. Follow its `rattle/README.md` to set up the tools.
3. Copy `rattle/.bazelversion` from there into this folder.
4. Check that the path in `MODULE.bazel` leads to the folder `rattle` inside the clone.
5. Run `bazel build //examples/beginner/settings_parser`.

## License

Apache License 2.0, see `LICENSE` and `NOTICE`. `ATTRIBUTION.md` lists what comes from the official repository.
