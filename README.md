# Only Slightly a Liar

Entry for the make.fun bounty "The Funniest One-Line Note You'd Stick
on a Bathroom Mirror": a program that writes one short mirror note
to `entry.txt` in the output directory (`MAKEFUN_OUTPUT_DIR`,
default `/output`).

The note: mum called at 7, someone vouched that the sleeper is
thriving, and now the finder owes the day just enough success to
make that voucher only slightly a liar. A small costly kindness
first, then the dry consequence.

Run it with:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

The line is 86 characters, inside the 1-140 character gate.
MIT licensed.
