<p align="center"><img src="sculpted-model.gif" width="640" alt="A large brain of points; the parts your questions use light up, the rest falls away, and they form a new, smaller brain"></p>

<h1 align="center">Sculpted models</h1>

<p align="center"><b>A new concept for language models:<br>a small model that keeps the reasoning of a large one.</b></p>

<p align="center"><a href="https://gabgiani.github.io/dafo-swarm-downloads/sculpted-models/">Open the page (with sound)</a> · <a href="https://gabgiani.github.io/dafo-swarm-downloads/sculpted-models/sculpted-model.mp4">Watch the film</a> · <img src="icon.png" width="18" alt=""> DAFO Model Sculpt for macOS</p>

---

## What is a sculpted model?

A sculptor starts with a whole block of stone and takes away what the figure does not need. A **sculpted model** starts with a whole mixture-of-experts model that is **large enough to have real knowledge and reasoning**, and takes away the experts your work does not use. What remains is the original material: nothing is retrained. An exam with your own questions checks that the reasoning is still there.

> **The piece can only be as good as the block.** Sculpting keeps what is already there; it never adds knowledge or reasoning. That is why it starts big.

| | |
|---|---|
| **LLM** | The whole block. It knows about a great many things, and it takes a great deal of memory. |
| **SLM** | Small from the start: it was trained that size. |
| **Sculpted model** | Comes from a large one, so it starts with its knowledge and reasoning. It carries what your work uses and leaves the rest of the experts out. |

- **The block stays whole.** Sculpting makes a copy, so one model gives different pieces for different jobs.
- **Nothing is stuck back on.** If your needs change, you go back to the block and sculpt again.
- **You can take away too much.** Every piece takes an exam with your questions; with more than 3 wrong answers it is thrown away.
- **It is not a list of subjects.** Experts are not labelled by topic. The app watches which ones your questions wake, and keeps those.

## How it works

```mermaid
flowchart TD
  A[Base model] --> B[Questions]
  B --> C[Judge]
  C --> D[Measure: the complete model answers]
  D --> E[Sculpt: keep the experts that were used]
  E --> F{Exam: more than 3 wrong?}
  F -- yes --> G[Discard and keep more experts] --> E
  F -- no --> H[Your sculpted model]
```

1. **Base model.** Qwen4 35B-A3B or Gemma 4 26B-A4B; the app downloads it.
2. **Questions.** Upload real ones, or have an AI agent write them and pick the good ones.
3. **Judge.** An agent of your DAFO Swarm grades every answer.
4. **Run.** The complete model answers, the experts it used are kept, and the result is examined.
5. **Compress (optional)** and **try it**.

## What to expect

- Not every cut passes: the exam says so.
- It is strongest on the kind of questions you gave.
- The exam grades written answers; it does not run tools yet.

## Requirements

- Mac with Apple silicon, macOS 14 or later.
- A disk with room for the base model (tens of GB).
- A DAFO Swarm, for the judge.

## Download

**[DAFO Model Sculpt 0.1.1 for Mac](https://github.com/gabgiani/dafo-swarm-downloads/releases/tag/model-sculpt-v0.1.1)** (research preview, 14 MB, signed and notarized).

Research software: on first launch you accept that it is provided as is and that you are responsible for its use.

---

The page is narrated by the DAFO Swarm node's own voice (Kokoro-82M, Apache-2.0); its music is synthesized for it.
