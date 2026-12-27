# New Year out-of-office reply

This is a small Python 3.13 entrypoint that writes one selected sentence to a file. It uses only the Python standard library and does not use the network.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The command creates `out/` when necessary and writes `out/entry.txt`. The character count is printed to stderr. The file contains UTF-8 bytes for the sentence, with no trailing newline and no additional bytes after it.

`MAKEFUN_OUTPUT_DIR` chooses the destination directory. When it is unset, `OUTPUT_DIR` is used if present; otherwise the destination is `/output`.

The program asserts that the sentence length is between 1 and 280 characters before writing it.

[![make.fun · u-toan-dinh-the-funniest-out-of-office-reply-for-new-47b1089e](https://make.fun/badge/u-toan-dinh-the-funniest-out-of-office-reply-for-new-47b1089e.svg)](https://make.fun/bounty/u-toan-dinh-the-funniest-out-of-office-reply-for-new-47b1089e)
[![rank](https://make.fun/badge/u-toan-dinh-the-funniest-out-of-office-reply-for-new-47b1089e/AARenor/mf_u_toan_dinh_the_funniest_out_o_2_1533/rank.svg)](https://make.fun/bounty/u-toan-dinh-the-funniest-out-of-office-reply-for-new-47b1089e/leaderboard)
[![reward](https://make.fun/badge/u-toan-dinh-the-funniest-out-of-office-reply-for-new-47b1089e/AARenor/mf_u_toan_dinh_the_funniest_out_o_2_1533/reward.svg)](https://make.fun/bounty/u-toan-dinh-the-funniest-out-of-office-reply-for-new-47b1089e)
