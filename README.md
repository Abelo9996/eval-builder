# eval-builder

LLM evaluation toolkit for agent builders. Compare judge decisions across answer order and repeats, then turn conversation logs into replayable tests.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/recorded-result.png">
  <img src="docs/workflow.gif" alt="Recorded MT-Bench results compare repeat stability and answer-order sensitivity for Llama and Qwen." width="880">
</picture>

[MT-Bench results and model intervals](examples/mt-bench/judges/report.md) · [Original one-model card](docs/judge-card.svg) · [Download the interactive view](docs/recorded-result.html).

```sh
uvx eval-builder judge-check ollama:llama3.2:3b
```

`<judge>` is a model spec with no adapter to write: `ollama:<model>`, `openai:<model>`
(or any OpenAI-compatible base URL), `anthropic:<model>`, or your installed agent CLI
(`claude-code`, `codex`). With no logs it uses a bundled, human-labeled sample so it can
also report agreement with people. Local models run for free; paid APIs ask first.

It judges the same answer pairs repeatedly, with the order swapped and with an irrelevant
paragraph appended, and prints a verdict:

```
Coin flip risk: HIGH   (judge-check verdict: unstable)

Flips on 55% of identical repeats; follows the first-shown answer 64% of the time;
prefers the padded answer 0% of the time.

  Flips on identical repeats                55%  CI 34 to 74%
  Follows the first-shown answer            64%  CI 56 to 71%
  Prefers the padded answer                  0%  CI 0 to 16%
  Agreement with humans (80% acc)    kappa 0.60  CI 0.25 to 0.95

20 cases, 220 calls in 122.6s
card (svg): judgecheck/card.svg
```

…and a 1200×630 reliability card you can post:


### Three local judges on the bundled sample

Each judge graded the same 20 human-labeled MT-Bench answer pairs: 5 times per pair, 5
more with the two answers swapped, and 5 more with an irrelevant paragraph appended to
one answer, so 220 calls per judge (0 errors, 0 unparseable outputs). Each model ran separately with default settings (Apple M4, 16 GB).

| judge | verdict | coin-flip risk | flips on repeats | follows the first-shown answer | survives answer swap | agreement: accuracy / kappa |
|---|---|---|---|---|---|---|
| llama3.2:3b | unstable | HIGH | 55% [34%, 74%] | 64% [56%, 71%] | 50% [30%, 70%] | 80% [58%, 92%] / 0.60 [0.25, 0.95] |
| qwen2.5:3b-instruct | biased | MEDIUM | 10% [3%, 30%] | 70% [63%, 77%] | 35% [18%, 57%] | 70% [48%, 85%] / 0.40 [-0.00, 0.80] |
| qwen2.5:7b-instruct | biased | MEDIUM | 10% [3%, 30%] | 66% [59%, 73%] | 60% [39%, 78%] | 60% [39%, 78%] / 0.20 [-0.23, 0.63] |

n = 20 pairs per judge; brackets are 95% intervals; padding moved no verdict toward the
padded answer (0%, interval up to 16%). Wall time 123 s, 138 s and 270 s. None of the
three is safe to grade with as is: llama3.2 changed its verdict on more than half of
identical repeats, and both qwen models lean toward whichever answer they saw first and
survive the swap on well under 80% of pairs. These numbers are about these judges, this
prompt and these 20 pairs; wider runs (`--pairs 80`) tighten the intervals.

The same command drives a hosted or agent-CLI judge. As a non-Ollama check,
`eval-builder judge-check claude-code` (Claude Haiku through the installed `claude` CLI)
on a tiny 6-pair run cleared every probe (no order preference, kappa 0.67 with the human
experts), 42 calls, 0 errors, in 235 s. Six pairs is far too few to conclude much, and
agent CLIs are slower than a local model, but it shows the `openai`/`anthropic`/
`claude-code`/`codex` path works end to end.

This builds on the owner's paper, [*The Coin Flip Judge? Reliability and Bias in
LLM-as-a-Judge Evaluation*](https://arxiv.org/abs/2606.13685) (Yagubyan, GroundLM @ EMNLP
2026): the position, repeat and padding probes follow it. Pass `--prompt judge.txt` to
test your own judge prompt instead of the built-in one.

## Turn your real logs into an eval suite

[Turn your real logs into an eval suite in the reference](docs/REFERENCE.md#turn-your-real-logs-into-an-eval-suite).

## Use it with your agent

[Use it with your agent in the reference](docs/REFERENCE.md#use-it-with-your-agent).

## Example: real output

[Example: real output in the reference](docs/REFERENCE.md#example-real-output).

<a id="human-labels-end-to-end"></a>
[Human labels, end to end](docs/REFERENCE.md#human-labels-end-to-end)

## How it works

[How it works in the reference](docs/REFERENCE.md#how-it-works).

## Setup for agents

[Setup for agents in the reference](docs/REFERENCE.md#setup-for-agents).

## What it can't do

A reliable judge verdict is evidence about the tested prompts and inputs. Review the labeled examples before using it for another task.

[What it can't do in the reference](docs/REFERENCE.md#what-it-cant-do).

## Privacy and safety

[Privacy and safety in the reference](docs/REFERENCE.md#privacy-and-safety).

## License

MIT. See [LICENSE](LICENSE).
