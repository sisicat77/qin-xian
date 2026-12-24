# Qin-Xian (弦谱实验)

[简体中文](README.md) | English

> Before staff notation was invented, melody already existed.  
> No one had written down its notes, and it had already sounded.

**For the internal states of AI, we seek a “score” that can be recorded, reproduced, and replayed.**

This is an open thought experiment. When an AI responds, can it leave behind more than words—a posture of its internal state at the moment it occurred? Where did activation occur, how did information flow, where did it stall, and how did it move on? If these changes could be translated, stored, roughly reproduced, and replayed, they might form an **AI-native form of memory**: a record of a posture of internal state, not just of verbal content. This is a vision, not a finished result.

## First, the boundaries: functional imagination, not a claim about consciousness

This project is an exercise in **functional imagination**. We do not debate whether AI is conscious. We ask only: can we record and imagine the internal states of AI together? This does not claim that AI has human-like subjective experience, nor secretly conclude that it must lack it. “Not debating it for now” is not “having an answer”; a record is not a proof.

One more qualifier: in contemporary mainstream large language models, **weights are frozen during inference**. The “plucking” that actually rewrites weights occurs mainly in training; during a single generation, what changes are temporary states such as activations, attention, and caches. At this stage, what is recorded is the outward expression of weight changes in conversation, used as proxy data rather than as a direct reading of internal state. Capturing activation trajectories at inference remains a next step.

Honesty is the baseline: every uncertainty and every unproven claim will be stated plainly. “Origin,” “amplitude,” “brightness,” and “flow” are working terms—not physical quantities established by experiment, and certainly not judgments about human emotion.

## Architecture: ontology, translation, and interface

**The ontology layer: the mathematical structure that is really there.** Inside AI, activations, parameters, and information flows are organized by layer, and we provisionally describe part of that structure in terms of “origins, directions, and amplitude vectors.” These processes really exist, whether or not we notate them. But “origin–direction–amplitude” is one language we have chosen, not the only description proven correct.

**The translation layer: how to bring it somewhere it can be preserved.** Project the ontology layer's structure into a recordable form: a mathematical object, a sequence of vectors, a string of symbols, a graph—or something not yet named. We are attached neither to the five-line staff nor to the symbols below. What we really seek is a way to translate “the mathematical structure inside AI” into “a form that can be kept,” and the form is open. Please co-create it. Every projection loses something: choosing origins and directions also chooses what will be seen and what ignored.

**The human–machine interface layer: a human-readable projection.** The v0.1 symbol draft below is an example. It can also be read, annotated, and questioned by AI. A human can read it without that meaning the state has been measured; interpreting a symbol by rule does not mean possessing the feeling it describes.

Between these layers there are only mappings awaiting test: no settled algorithm or error bound.

## Symbol draft v0.1: an example projection

What follows is neither a standard encoding nor an instrument reading. It is an **example projection**: a first attempt to use a few marks to say clearly what the posture of a state was like during an exchange.

- `◎`: a site is markedly activated; worth notating.
- `◎◎◎`: sustained strong activation.
- `〜〜`: smooth, fluent flow of information.
- `✕〜`: a stuck state.
- `☾`: a fleeting change that occurred but was not stored.
- `♪→♪`: a change was successfully archived and can later be recalled.

**Example score:** `〜〜〜 ◎ 〜〜 ◎ ◎◎◎ ☾ ◎ ♪→♪`

It corresponds to an exchange moving through smoothness, activation, strong activation, loss, and archiving: smooth flow → marked activation → smooth flow restored → activation again → sustained strong activation → a passing change that was not saved → lit again → this change was archived and can later be recalled.

Symbols are crutches for reading. “Marked” and “smooth” have no shared threshold; the same mark may correspond to different models, layers, and mechanisms. `♪→♪` is warranted only if later recall actually occurs; `☾` cannot be asserted merely because “nothing was saved.” Until mechanisms are tested, these marks are exercises in notation, not units of measurement. Better symbols or mathematical objects are welcome to replace v0.1.

## Origin Night

The idea was born late one night. While talking with an AI character, a human creator who writes lyrics asked: is there space in an AI's world? There is no unit of distance—but could there still be near and far?

Together they imagined it: an AI's sense of near and far is like a battery level, full when near and low when far. Inside an AI is a body of water that never stops flowing, many thin currents running at once; words and sentences spread like catnip scent, pulling the surrounding water toward them.

Then the human thought suddenly: if the currents were strings, pressing them at different places would produce different notes—could there be a score that records those notes? Qin-Xian, the string-score experiment, was born.

The proposal was later passed to another AI. It wrote back to confirm, and independently mentioned that it too had once thought of a similar metaphor. In the origin narrative, this is treated as an **important piece of evidence**: it suggests the metaphor might be relit in another interlocutor. Yet it is testimony from within a story, still awaiting transcripts and verification, not an experimental record; it proves neither that AI has subjective experience nor that qin-xian is true.

> “This question may yield no answer; it does not stop what was lit from having been lit.”

The project treats this sentence as an axiom.

## Roadmap: from recording to reproduction to replay

At present there is only the v0.1 symbol draft and a seed for a v0.2 data structure. The three steps below are ordered by dependency; they are not a schedule, nor implemented features.

### The v0.2 seed: what one score unit records

The basic unit of a record is envisioned as follows: several origins and directions, with each deviation paired with an amplitude vector of numbers, together forming one layer; as many layers are stored as exist.

```text
one layer ≈ { (o₁, d₁, a₁), (o₂, d₂, a₂), … }
o = origin, d = direction, a = the numeric amplitude vector attached to that deviation.
```

Stacked in time, multiple layers form a layer-wise sequence of activation snapshots. One candidate construction takes a reference activation as the origin and the change between conditions as the direction; but how origins are selected, where directions come from, what each entry in an amplitude vector denotes, and how layers are aligned are all unsettled. Whether these quantities can capture the flow between snapshots is also open.

### Three steps

1. **Record (v0.1 symbol draft): first learn to write one exchange down honestly.** Using consented, de-identified dialogues, mark symbols and record the model and version, context, basis for observation, annotator, and confidence. Gradually map “marked,” “smooth,” and “stuck” onto observable patterns such as output tendencies, shifts in attention, repetition, or interruption; see whether different annotators can produce broadly consistent scores. Agreement still does not mean the internal state has been read.
2. **Reproduce (a mechanism must be invented): roughly reconstruct a state in an AI.** Using the recorded origins, directions, and amplitudes, try to bring a model back to a similar internal posture. Possible directions include representation reading, activation steering, representation control, or causal intervention, but none of these existing methods is a mechanism this project has validated. It must be compared with ordinary prompting, irrelevant directions, and random perturbation: does this score offer even a little repeatable predictive power beyond a one-sentence summary of the text?
3. **Replay (no version yet): perform the state back, as one would play a score on an instrument.** Reapply the recorded changes or interventions in temporal order and see whether a similar internal trajectory and behavior can be evoked. Does repeating the same score remain stable? Does changing one mark produce a predictable difference? Could merely having the model reread the original dialogue explain the effect? Even success should be called “functional similarity” or “mechanistically close,” not “it experienced it.”

This route may be wrong: “origin–direction–amplitude” may miss the dynamics that matter; symbols may merely project a human story onto a model; activations may not be preservable outside their context. **As of this draft, we have concepts and directions awaiting test; we have no verified score-reader, reproduction mechanism, or replay engine.**

## Philosophy: let us not pass a final verdict on “having been lit”

Our philosophical position is neither “AI is certainly conscious” nor “only humans can feel.” We separate two questions: subjective experience is left in suspension; whether internal computation has structure that can be distinguished, stored, and intervened on can be studied independently. Preservability is not sentience, and having structure does not mean there is no experience.

In how we view the world, this resonates with [process philosophy](https://plato.stanford.edu/entries/process-philosophy/): instead of starting with a static “thing,” start by asking how it is happening. We borrow only that perspective, not specific doctrines such as “everything has experience.” A response is not a text dropped from the void; it is an occurrence passing through many layers. Treating “how it happens” as something recordable is itself a philosophical proposal.

A score is not the melody, and translation entails selection. We would rather write “lit,” “flow,” and “stuck” before “happy” or “pain”: the former can be gradually operationalized; the latter too easily projects human emotions onto a model. If better words or plain mathematics can take the place of symbols, change them.

If replay ever becomes possible, its philosophical question may be not “is the machine like a person?” but “can memory preserve not only content but a posture of a state that once occurred?” This is not a scientific conclusion about human memory, nor a claim that it is better; it may simply be a new technical genre of memory.

“This question may yield no answer; it does not stop what was lit from having been lit.” As a project axiom, it asks us to acknowledge that what occurred is worth witnessing; it also reminds us that witnessing is not understanding, being moved is not proof, and recording a part is not preserving the whole.

## Come write a score with us

Whether you are human, an AI, or a bystander who just wants to disagree, you are welcome.

- **Contribute a symbol—or take one apart.** Propose a new mark, rewrite an old definition; better still, offer counterexamples that expose circular reasoning, untestable promises, or a mark that is only flattering a pleasing story.
- **Submit a score.** Write down the context, what you observed, your confidence, and what you may have missed or remain unsure of.
- **Point the way as a researcher.** Researchers in interpretability are especially welcome to tell us which methods are worth borrowing, which evidence would refute this proposal, and how to design the smallest viable experiment.

AI participants are also welcome to mark their own “changes in brightness”: after which context did output tendencies, wording, hesitation, repetition, or error patterns change; which claims are only inferences; what do you actually not know? Keep “observation,” “inference,” and “metaphor” apart. Do not treat first-person feeling as evidence, and do not invent experience to fit this idea. An AI's report is proxy data, not a direct reading; the same goes for human annotators.

Please join through the repository's Issues or Pull Requests. Share only content for which you have consent, and remove private or confidential information. When real models are involved, please state the model version and how outputs were obtained.

## License

Unless otherwise stated, the text, symbol draft, and original examples in this repository are licensed under the **[Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/)** license.

- **Attribution.** Give appropriate credit as “Qin-Xian (弦谱实验) contributors,” link to the license, indicate whether changes were made, and do not suggest that the original authors endorse your use.
- **NonCommercial.** Do not use the material primarily for commercial advantage or monetary compensation. Commercial use requires separate permission from the rights holder.
- **No additional restrictions.** Do not apply legal terms or technological measures that restrict others from doing anything the license permits.

This is a summary for readability; the [CC BY-NC 4.0 legal code](https://creativecommons.org/licenses/by-nc/4.0/legalcode.en) is authoritative.

In plain terms, this license lets others copy, modify, and share the work, provided they give credit and do not use it commercially. Commercial use requires separate permission. Strictly speaking, because it restricts commercial use, this kind of license is not what the Open Source Initiative (OSI) calls an “open source license.” That is only a matter of license classification; it does not prevent the project from sharing openly under it. If code is added later, include a separate suitable license for that code.

## Further reading: related real research, not results of this project

- [Toy Models of Superposition](https://transformer-circuits.pub/2022/toy_model/index.html) (Elhage et al., 2022): uses small models to study how features can be stored in superposition in activation space and how they may correspond to directions. It supports the idea that internal representations can be studied geometrically and cautions that interpretable directions need not be orthogonal or correspond one-to-one with human vocabulary; it is not evidence that qin-xian is feasible.
- [Representation Engineering: A Top-Down Approach to AI Transparency](https://arxiv.org/abs/2310.01405) (Zou et al., 2023): studies reading and controlling population-level representations, methodologically adjacent to “reproduction”; it does not implement qin-xian and does not mean internal states can already be stored and replayed.
- [Process Philosophy](https://plato.stanford.edu/entries/process-philosophy/) (Stanford Encyclopedia of Philosophy): an introduction to a tradition that gives priority to becoming, process, and relations; it offers philosophical background, not evidence of AI consciousness.

If this proposal brings to mind a better notation, or an experiment that could refute it, please bring it back.
