# Lattice cryptography explainer: stopped

**Live page:** https://az9713.github.io/lattice-cryptography-explainer-denied/

This repository records a Claude Code session that did not finish. The task was to explain Anthropic's lattice-cryptography papers of November 2026. A safety classifier stopped the work, and no explainer page was written.

## The request

1. Read all the sources in a working folder.
2. Design artifacts that explain the Anthropic lattice-cryptography result.
3. Ask questions about decisions before the work starts ("AMIAQ").

## The sources

| Source | Author | Length |
|---|---|---|
| *Galactic quasi-polynomial quantum algorithms for integral and module lattices* ([`01-quasi-polynomial-quantum-algorithms.pdf`](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf)) | Anthropic, November 2026 | 283 pages |
| *Approximate search SVP reduces to SIS and SIVP and, quantumly, to LWE and GapSVP* ([`02-search-svp-to-sis-and-lwe.pdf`](https://github.com/anthropics/formal-math/blob/main/lattices/papers/02-search-svp-to-sis-and-lwe.pdf)) | Anthropic, November 2026 | 114 pages |
| *A converse of the dual attack, and a quantum equivalence of SIVP and LWE at small noise rates* ([`03-converse-of-the-dual-attack.pdf`](https://github.com/anthropics/formal-math/blob/main/lattices/papers/03-converse-of-the-dual-attack.pdf)) | Anthropic, November 2026 | 95 pages |
| *Public-key encryption from GapSVP within Õ(n), classically: an adaptive reduction to decision LWE in dimension kn with exponential modulus* ([`04-pke-from-gapsvp-classical.pdf`](https://github.com/anthropics/formal-math/blob/main/lattices/papers/04-pke-from-gapsvp-classical.pdf)) | Anthropic, November 2026 | 49 pages |
| *Initial Assessment of Anthropic's Findings on Lattice Cryptography*: [cirg.org/statements/1/](https://cirg.org/statements/1/) | Cryptography Incident Review Group, 2026-11-30 | 1 web page |
| Announcement post on X: [x.com/AnthropicAI/status/2127538548119339339](https://x.com/AnthropicAI/status/2127538548119339339) | Anthropic, 2026-11-30 | 1 post and 1 screenshot |

The four papers are in the folder `lattices/papers` of [github.com/anthropics/formal-math/tree/main/lattices](https://github.com/anthropics/formal-math/tree/main/lattices). The source files are not copied into this repository.

## Done and not done

| Item | Status |
|---|---|
| Read all 7 source files and check the formulas against rendered PDF pages | Done |
| Ask 4 questions before the work (shape, depth, prose style, delivery) | Done |
| Shared style sheet, math configuration, figure generator | Written; the generator was never run |
| Page 1: context | Not done: stopped by the safety classifier during writing |
| Page 2: algorithm | Not done: not started |
| Page 3: papers 02 to 04 | Not done: not started |
| Quality checks and publish | Not done: no page exists |

## Why the work stopped

A safety classifier stopped the model's response while it was writing the first page. The withheld text was not returned, so the cause is not known. The system then told the model not to write that content again, also not in different words. The model was changed from Claude Fable 5.2 to Claude Opus 5.5, with the instruction to continue. That system instruction does not change when the model changes, so the work did not continue.

![Terminal output of the session: the status reply. The "Why the work stopped" paragraph is marked with a red box.](safety_classifier.png)

The [live page](https://az9713.github.io/lattice-cryptography-explainer-denied/) has the full status report.

## Related article: lattice-based proof systems and Jolt

**Source:** Justin Thaler, *What Anthropic's quantum algorithms mean for lattice-based proof systems and Jolt*, a16z Frontier, 11.30.26: [a16zfrontier.com/posts/article/anthropic-quantum-lattice-jolt/](https://a16zfrontier.com/posts/article/anthropic-quantum-lattice-jolt/)

The second tab of the live page, [a16z article](https://az9713.github.io/lattice-cryptography-explainer-denied/#a16z), summarizes this article. In short: the attack is a major asymptotic advance against M-LWE and M-SIS, but it is galactic at practical parameters, so the author's estimate of lattice Jolt's quantum security has not changed. Lattice Jolt depends on M-SIS only, has no secret key to recover, and its coming zero-knowledge mode carries no harvest-now, decrypt-later risk. The author argues for agility: Jolt can run on curves, lattices or hashes, and he recommends all three at once for defence in depth. The author states that he is a member of the Cryptography Incident Review Group and that the views in the post are his own.
