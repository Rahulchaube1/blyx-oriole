# Blyx Oriole

Decide whether a scheduled revision can go live after independent review.

This extension includes the Blyx Oriole 0.1.0 source, a runnable example and completions for its public functions. It uses the Blyx Language extension for syntax highlighting and execution.

## Run in the editor

1. Open an empty file named `oriole-demo.blyx`.
2. Type `blyx-oriole-demo` and select **Oriole — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
1
1
0
8
```

## Use Oriole in a project

Extract the starter into a new folder. It contains `main.blyx`, the licensed framework source in `vendor/oriole`, and a VS Code task. With the Blyx 0.2.1 compiler and host toolchain installed, run `blyxc native-run main.blyx` from that folder. Type `blyx-oriole-` in a Blyx file to see the framework completions. [Download the starter ZIP](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-oriole-starter-0.1.0.zip)

[API and input requirements](https://www.blyx-lang.space/packages/oriole) · [Framework source](https://github.com/Rahulchaube1/blyx-oriole/tree/358f4490d88c51b75b6a0736b8d139b4bc52a4b7) · [Report an issue](https://github.com/Rahulchaube1/blyx-oriole/issues)

[GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) · [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube)
