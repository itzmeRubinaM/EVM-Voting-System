<div align="center">

# EVM Voting System

**Run a mock election in your terminal.**

![Java](https://img.shields.io/badge/Java-JDK%2017%2B-ED8B00?style=flat-square)
![Console](https://img.shields.io/badge/Console-Scanner-2456A4?style=flat-square)
[![MIT](https://img.shields.io/badge/License-MIT-238C70?style=flat-square)](LICENSE)

[Read the source](EVM.java) · [Try an election](#try-an-election) · [Explore ties](#test-the-count)

</div>

## Try an election

With a JDK installed, run these commands from the project root.

```sh
javac EVM.java
java EVM
```

Enter one number at each prompt. Each choice updates a counter in memory. Enter **0** to close voting and print the result.

| 1 | 2 | 3 | 4 | 0 |
| :---: | :---: | :---: | :---: | :---: |
| Candidate A | Candidate B | Candidate C | None of the above | Show results |

## Test the count

Try each sequence in a fresh session. The final zero ends the round.

| Input | Expected result | What it demonstrates |
| --- | --- | --- |
| `1 2 1 4 0` | A wins with two votes | NOTA has its own count |
| `2 3 0` | B and C tie | Two candidates share the lead |
| `1 2 3 0` | Three-way tie | All candidate totals match |
| `4 4 0` | Three-way tie at zero | NOTA is excluded from the winner comparison |

### Inside the program

Follow the input loop in [EVM.java](EVM.java) from `Scanner.nextInt()` through the switch and the final `Math.max` comparison. Out-of-range integers trigger another prompt. Non-numeric input can end the program.

This is a classroom simulation. It has no voter identity checks, persistent storage or election audit trail.

[MIT license](LICENSE)
