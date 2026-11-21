## Decide when a reviewed revision can go live

Returns [publish now, lifecycle phase, approvals missing, ticks to next transition]. The caller supplies the clock and persists the revision. Invalid arguments and nonfinite results return an empty vector.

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

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-oriole)
