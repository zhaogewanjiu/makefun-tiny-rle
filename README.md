# Tiny RLE

[![make.fun · u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/zhaogewanjiu/makefun-tiny-rle/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/zhaogewanjiu/makefun-tiny-rle/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

A tiny Node.js 22 entry for the make.fun bounty
[Tiny RLE: Shortest Node 22 Run-Length Encoder Wins](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e).

`main.ts` reads the single case in `/input`, drops the count line, and
run-length encodes each uppercase string: every maximal run of one letter
becomes its length followed by the letter, so `AAABBC` turns into `3A2B1C`.
The answers are written to the matching file in `/output`, one per line.

The whole encoder is one regex replace per line: short to ship, and linear
in the input size, so even 100 lines of 10,000 letters finish fast.

## License

MIT
