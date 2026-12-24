# GLM-5.3 on four DGX Sparks

Runs GLM-5.3 qh322 split across four DGX Sparks with 393,216 tokens of FP8 KV shared by up to 3 sessions, and the KFly drafter. One session can use up to 393,216 tokens of context when the others are idle.

Use it for text. It accepts pictures, but [often misreads them](#pictures).

## Run it

You need four DGX Sparks (128 GB each) joined by their fast network ports (ConnectX) through a switch, about 630 GB of free disk on each, and tesserax 0.8.20 or newer on all four.

Each Spark runs its own tesserax process with its own `--rank`: 0 on the first Spark, then 1, 2 and 3. Replace the four addresses with those of the fast network ports. From a clone of this repo on each Spark:

```bash
# The same on every Spark
PEERS=<spark1-ip>:19462,<spark2-ip>:19462,<spark3-ip>:19462,<spark4-ip>:19462

# On Sparks 2, 3 and 4, with --rank 1, 2 and 3
tesserax --recipe ./dgx-spark-4x serve --rank 1 --peers $PEERS \
  --verbs rocep1s0f0:5,roceP2p1s0f0:5 --join-timeout 1800

# On the first Spark, which answers requests on port 8000
tesserax --recipe ./dgx-spark-4x serve --rank 0 --peers $PEERS \
  --verbs rocep1s0f0:5,roceP2p1s0f0:5 --join-timeout 1800 --port 8000
```

`--verbs` names the network devices to use, each with its GID index. These are the values from our test. Yours may differ: `ibv_devices` lists the names and `show_gids` lists the indexes.

To run it without a clone, replace `./dgx-spark-4x` with the `git+https://...` address in the main [README](https://github.com/bertholomus/glm-5.3-exlr8-tessera#readme). Add `--host 0.0.0.0` to the command on the first Spark to reach the server from other machines.

**The first start is slow.** It downloads about 627 GB on each Spark. After that, our first start took almost 2 hours, with long stretches where nothing was printed. Our weights came over the network, so a local SSD may be faster. Close other programs first and leave swap on: while loading, free memory fell to about 1 GiB and swap use peaked at 16 GB.

**If the start ends with `rank 1 never reached round 6`** (the numbers can differ), that Spark was still loading. Once the first Spark has finished loading, tesserax 0.8.20 waits 5 minutes for the others, and `--join-timeout` does not change that. Keep the weights on a local disk of every Spark so they load at about the same speed. If one Spark is still slower, make it the first one (`--rank 0`).

The drafter and the vision files are licensed for non-commercial use only (CC BY-NC-ND 4.0).

## Measured speed

tesserax 0.8.20, 2026-12-23. One-session numbers are the average of 6 runs.

| Test | Result |
|---|---|
| One session, code | 67.0 tok/s |
| One session, prose | 34.8 tok/s |
| One session, structured output | 90.1 tok/s |
| 2 sessions, total | 74.1 tok/s |
| Reading an 8K / 32K / 128K prompt | 1,268 / 1,544 / 1,374 tok/s |

This run passed count to 200 (3 of 3) and found the hidden fact in a 128K prompt.

## Load test

3 sessions ran at once for 40 minutes with short, 8K, 32K and 128K prompts (up to 167K tokens) and pictures.

- 183 requests finished with no errors and no loops.
- At least 6.7 GiB of memory stayed free on every Spark.
- The longest wait for an answer was 4.4 minutes (265 seconds).
- The model found the right item in a long list 56 times out of 63. In a second test it missed two more. We asked those two again with nothing else running, and it missed both again. Double-check facts it pulls from very long lists.

## Pictures

The picture add-on, [glm-5.3-vision](https://huggingface.co/kindlingai/glm-5.3-vision), is an early version. Its authors trained it for only 120 steps.

- It named the color of a plain picture correctly at 1024x1024, 1920x1080 and 2048x2048. At 1568x1568 and nearby sizes it was wrong almost every time.
- We gave it 12 pictures with three words, a number and a colored circle. With default settings it got everything right in 1 of 12, and it often repeated itself.
