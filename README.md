<img src="assets/sketch.svg" width="100%" alt="Hand-drawn doodles introducing Adwait, a computer science student at BITS Pilani, class of 2029.">

I'm a second-year computer science student at BITS Pilani, focused on machine learning and deep learning. I'm looking for ML internships, ideally with a research component.

### Research projects

- [self-healing-nca](https://github.com/adwaitm1301/self-healing-nca): a neural cellular automaton in PyTorch (8,336 parameters) that grows an image from one cell and repairs damage to it, reproducing a 2020 paper. I compared training with and without damage: damage training gave fewer bad failures in three of four tests, but large cuts still don't always heal
- [grokking-efficiency](https://github.com/adwaitm1301/grokking-efficiency): a small re-implementation of a 2026 study on grokking, with three seeds and 20,000 epochs per run. Orthograd reached 27% test accuracy against 19% without it, but full grokking never appeared, so the paper's main claim is still untested
- [loophole-finder](https://github.com/adwaitm1301/loophole-finder): uses the Z3 solver to find what AI-written policy logic wrongly allows. In a small first test it closed every loophole in two of three airline rules; the third was too strict, which it can't fix yet
- [catch-the-faker](https://github.com/adwaitm1301/catch-the-faker): a small replication of a 2026 study on whether you can tell when a language model is failing a test on purpose, plus a detector. The code is tested; the model runs haven't been done yet

### Other projects

- [argue-back](https://github.com/adwaitm1301/argue-back): a Chrome extension that labels each sentence of an AI answer as known, inferred or guessed, by a model's own estimate ([live site](https://argue-back.vercel.app))
- [cooperation-arena](https://github.com/adwaitm1301/cooperation-arena): prisoner's dilemma strategies competing and evolving, in plain Java. With 5% of moves flipped by mistake, TitForTat survived in 88.2% of 500 runs

### Merged open source work

- [Apache Superset](https://github.com/apache/superset/pull/46848): time filters on Postgres now work when dates are stored as text (co-authored)
- [OpenAI Whisper](https://github.com/openai/whisper/pull/2815): added JSONL output
- [ffn](https://github.com/pmorissette/ffn/pull/472): months with no data were being counted as losses
- [book-to-skill](https://github.com/virgiliojr94/book-to-skill/pull/88): stray Roman numerals were being read as chapters

**Languages and tools:** Python, C++, Java, TypeScript, PyTorch, Z3

[adwait.site](https://www.adwait.site) · [LinkedIn](https://linkedin.com/in/adwaitm1301)
