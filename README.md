![AUREL: the AI partner behind one builder's many projects](assets/banner.png)

# AUREL: ideas for building an AI partner

AUREL is a private AI partner built by [Al Rizqi](https://alrizqi.com). She helps one person run many projects: she remembers what was decided, checks before she acts, and asks a human before anything risky.

This repository explains the **ideas** behind her in plain language. It is for reading and learning. It is not her source code, and there is nothing to install.

## The whole idea in one picture

```mermaid
flowchart LR
    A[Perceive] --> B[Recall]
    B --> C[Reason]
    C --> D{Risky?}
    D -- no --> F[Act]
    D -- yes --> E[Ask a human]
    E -- approved --> F
    E -- no, or no answer --> G[Do nothing, and say so]
    F --> H[Check the result]
    H --> I[Record]
    G --> I
    I --> J[Reflect]
    J -. lessons .-> B
```

## Read in this order

| | Topic | The idea in one line |
|---|---|---|
| 1 | [Partner, not assistant](docs/1-partner-not-assistant.md) | An assistant tries to please you. A partner tries to get it right with you. |
| 2 | [Identity over model](docs/2-identity-over-model.md) | The language model is the engine, not the self. |
| 3 | [Memory with sources](docs/3-memory-with-sources.md) | A memory is only useful if you know where it came from. |
| 4 | [Ask first](docs/4-ask-first.md) | Easy to undo and touches nobody else: do it. Everything else: ask. |
| 5 | [Reflection](docs/5-reflection.md) | Look back every day, and let the lessons change tomorrow. |
| 6 | [Lessons and failures](docs/6-lessons-and-failures.md) | What went wrong, and what it taught us. |

## Use it today

You don't need a custom system. These work with any AI chat tool:

- [Partner instructions](templates/partner-instructions.md): paste into your AI's settings
- [Project snapshot](templates/snapshot.md): give your AI a memory between chats
- [Permission sheet](templates/permission-sheet.md): decide what your AI may do alone

## Straight answers

**Can I use AUREL?** No. She is a private system made for one person. The ideas are yours to use.

**Will the code be published?** There is no plan for that. She works with private data and real machines, so how she is built stays private.

**Is she conscious?** No. She can talk as if she has a point of view, and her design gives her memory and a careful kind of agency. That is not consciousness, and we keep the two apart on purpose.

**Does she trade or move money?** No.

**Which AI model does she use?** It can change. That is the point of [idea 2](docs/2-identity-over-model.md).

## License

Text and templates: [CC BY 4.0](LICENSE). Use and change them, also commercially, as long as you credit "AUREL by Al Rizqi" with a link to [aurel.alrizqi.com](https://aurel.alrizqi.com). The AUREL name, logo and banner are not part of that license.
