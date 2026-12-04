# DFA Minimization

Command-line tool to minimize Deterministic Finite Automata (DFA) using the table-filling algorithm, built in pure Python with zero external dependencies. It parses a DFA from a `.txt` file, runs the full minimization pipeline, displays both the original and minimized automata, and allows interactive string testing to verify language equivalence.

> **Academic Context:** Originally developed as a group assignment for the **Formal Languages and Theory of Computation** (*Linguagens Formais e Teoria da Computação*) class, part of the **B.Sc. in Computer Science** degree at **Universidade Federal Fluminense (UFF)**. This fork maintains an English-documented version for portfolio purposes, focusing on a clean, dependency-free implementation of the formal state-equivalence algorithm.

## How to Run

Requires **Python 3** (no third-party libraries needed). From the repository root, run:

```bash
python src/main.py
```

The interactive menu lists all `.txt` files inside the `exemplos/` directory. You can select a test file by its list number or by typing its filename (with or without the `.txt` extension). After generating the minimized DFA, the program also prompts you to test input strings against both machines.

## Input File Format

Automata are defined in plain `.txt` files with a 4-line header followed by one transition per line in the format `origin symbol destination` (blank lines and `#` comments are ignored):

```text
estados: q0 q1 q2 q3 q4 q5
alfabeto: a b
inicial: q0
finais: q3
q0 a q1
q0 b q2
...
```

The input DFA does not need to be complete: if any state lacks a transition for a symbol in the alphabet, the algorithm automatically completes the automaton in Step 0.

## Project Structure

- `src/automato.py`: Reads and validates the deterministic 5-tuple structure from `.txt` files, formats console output, and simulates string recognition.
- `src/minimizador.py`: Implements the complete minimization algorithm (completing partial DFAs, running the table-filling equivalence partition, merging equivalent states, and pruning invalid states).
- `src/main.py`: Interactive terminal menu to pick test files, inspect step-by-step minimization logs, and compare string acceptance between the original and minimized DFAs.
- `exemplos/`: Sample `.txt` test cases covering complete DFAs, incomplete DFAs, unreachable/dead states, and already-minimal automata.

## How the Minimization Works

1. **Complete the DFA (Step 0):** If any state is missing a transition for an alphabet symbol, creates a non-final sink state (`P`) and redirects all missing transitions (plus self-loops on `P`) to it.
2. **Table-Filling Equivalence Partition (Steps 1–3):**
   - Initially marks every pair consisting of one accepting (final) state and one non-accepting state as distinguishable (not equivalent).
   - Iterates in rounds: if a pair $(p, q)$ transitions on any symbol into a pair of destination states that is already marked, $(p, q)$ is also marked. Repeats until a full pass marks no new pairs.
3. **Merge Equivalence Classes (Step 4):** Unmarked pairs are equivalent and are merged into a single state in the new automaton $M'$, concatenating their labels (e.g., `2,3` or `1,3,5`).
4. **Prune Invalid States (Steps 5–6):** Removes from $M'$ any state unreachable from the initial state as well as dead/sink states (such as `P`) from which no accepting state can be reached, returning the final minimal DFA.

## Scope & Limitations

- Accepts **Deterministic Finite Automata (DFA)** only; NFA-to-DFA conversion is out of scope.
- State names and alphabet symbols are parsed by whitespace in `.txt` files, so individual labels cannot contain spaces.
- **Empty-language edge case:** If no accepting state is reachable from the initial state ($L(M) = \emptyset$), the algorithm preserves only the initial state with no transitions so the state set $K'$ remains non-empty as required by formal definition.redits

## Credits

Built in collaboration with [@mariaffp](https://github.com/mariaffp).