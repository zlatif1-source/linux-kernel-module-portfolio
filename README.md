# Rock-paper-scissors in the Linux kernel

**C · Linux character devices · Debian · Concurrency**

## What I built

I wrote a Linux kernel module that lets a program play rock-paper-scissors by opening `/dev/rps`. The part I wanted to understand was how two programs could open the same device, play at the same time, and still get a consistent score.

## How a round works

I chose a text interface so I could try a move from a terminal before writing a test program. The program sends a move and reads back the result. The module owns the game state, so closing the terminal doesn't erase the score.

```mermaid
sequenceDiagram
    participant A as Player A
    participant D as /dev/rps
    participant K as Kernel module
    participant B as Player B
    A->>D: Write a move
    D->>K: Handle the write
    K->>K: Play the round and update the score
    B->>D: Read the game state
    D->>K: Request a snapshot
    K-->>D: Last round and totals
    D-->>B: Return text
```

The device path is the entry point. Linux routes file operations to the module. Since different processes can reach the same counters, each update has to keep the outcome and the totals together. Otherwise a reader could see a new result alongside an old score.

## The hardest bug

I got stuck before I could play a single round. I expected the module to compile on my Debian VM, but the build couldn't find the kernel headers. The first question was whether the build was looking in the right place.

I checked the running kernel with `uname -r` and looked for the corresponding `build` link under `/lib/modules/`. The link was missing for the kernel I had actually booted. That explained why the build stopped before I could test any of the game logic.

I installed the matching kernel headers package, rebuilt the module, and loaded it. Seeing `/dev/rps` appear confirmed that the module had registered the device. I still needed to check that a program could use it, so I tried a few moves and ran the functional tests.

Now I check the running kernel and its build directory together. A VM can boot a custom kernel even when the development files installed on disk are for a different release.

## Test results

All **16 functional tests passed**. Here are selected observations from my terminal and test runs.

| Check | What I observed | What it verified |
| --- | --- | --- |
| Play three rounds | `wins=1 losses=1 ties=1` | Each round contributed to the total. |
| Send `lizard` | `Invalid argument` | The device rejected an unknown move. |
| Reset the game | All counters returned to zero and the last round cleared. | A new game started without stale results. |
| Play concurrently | 63 wins, 68 losses, 69 ties in one run | All 200 rounds were accounted for. |

I ran the concurrent test three times. The useful number was the sum. In the run above, **63 + 68 + 69 = 200**. Each run reached 200. That gave me a way to spot missing updates even though the individual outcomes varied. A correct total alone can't rule out every race.

## The detail I'm proud of

A program can read the score in small pieces. Suppose one player reads half the result, another player makes a move, and the first player finishes reading. Which round should the second half describe?

I tested that the first reader could finish its original snapshot. This covered a case the final score check would miss, since the counters could add up perfectly while a reader still got pieces of two different rounds.

## What I'd change

I'd start the concurrency tests earlier and vary both the number of players and the size of each read. I'd also record those settings with each result so I could repeat the same workload if a failure only showed up occasionally.

## Skills I practiced

- Writing and loading a Linux kernel module in C
- Working with character devices and user-space file operations
- Reasoning about shared state and synchronization
- Diagnosing kernel build problems on Debian
- Testing invalid input, partial reads, and concurrent updates

---

The full implementation stays in a private academic repository. Private code review can be arranged upon request with instructor approval, subject to course policy.
