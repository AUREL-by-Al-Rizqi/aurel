# 2. Identity over model

> The language model is the engine, not the self.

Language models are replaced often. If everything your AI knows about you lives inside one model or one company's chat history, you start over each time you switch.

So AUREL is designed the other way round. The model does the thinking, and everything that makes her *her* lives outside it.

```mermaid
flowchart TB
    subgraph S[Stays]
        direction LR
        I[Identity] ~~~ M[Memory] ~~~ V[Values] ~~~ C[Commitments] ~~~ H[History]
    end
    S --> P[Model interface]
    P --> A[Model today]
    P -.-> B[Model tomorrow]
```

## What should survive a model change

- Who she is and what she values
- What she remembers, and where each memory came from
- What she promised
- What was decided, and why
- What she learned from her mistakes

## What may change

Tone, speed, cost, and how well she handles hard problems. A new engine does feel different. That is normal, and it is worth saying so instead of hiding it.

## Honest about what she is

An AI with a name and a memory is easy to mistake for more than it is. The project keeps three things apart:

1. An AI that **talks as if** it is conscious
2. An AI with lasting identity, memory and a careful kind of agency
3. An AI that **is** conscious

The second is what this project works on. The first proves nothing. The third is an open question, and AUREL does not claim it.

## Try it

Keep your preferences, decisions and project notes in plain files that you own. Any AI can read a text file, so switching tools costs you minutes.

Next: [Memory with sources](3-memory-with-sources.md)
