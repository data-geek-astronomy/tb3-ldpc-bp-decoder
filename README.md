# TB3 Task Submission: `ldpc-bp-decoder`

**Task fork**: [data-geek-astronomy/terminal-bench-3 @ task/ldpc-bp-decoder](https://github.com/data-geek-astronomy/terminal-bench-3/tree/task/ldpc-bp-decoder)

---

## Task Description

**Domain**: Information Theory / Error-Correcting Codes

A binary message has been encoded with a **(504, 252) regular (3,6)-LDPC code** and transmitted over an AWGN channel at Eb/N0 = 3.0 dB using BPSK modulation. The agent receives the parity check matrix H and the log-likelihood ratios (LLRs) of the received signal. It must implement the **sum-product belief propagation (BP) algorithm** and save the decoded 504-bit codeword to `/app/output/decoded.npy`.

**Verification (two independent checks)**:
1. **Parity check**: `H @ decoded % 2 == 0` for all 252 rows
2. **Exact match**: `decoded == sent_codeword` (ground truth baked into verifier image, never accessible to the agent)

**Why both checks**: The agent could craft a different valid codeword satisfying parity; the exact-match check prevents this. Together they are cheat-proof.

---

## Why This Fails Frontier Models

At 3 dB SNR, hard decisions (sign of LLR) give **~8.3% BER (42 errors)** — always failing verification. Correct sum-product BP decodes to **0% BER**, converging in 5 iterations on this instance.

Frontier models (Claude Opus 4.8, GPT-5.5) know the BP algorithm conceptually but fail for these reasons:

| Failure mode | Consequence |
|---|---|
| Wrong check-node formula (sum instead of `Π tanh`) | Wrong messages → no convergence |
| Missing log-domain / arctanh | Numerical overflow, NaN outputs |
| Incorrect "exclude-self" step | Messages carry self-information, infinite loop |
| Wrong LLR sign convention (positive → bit 1 instead of 0) | Inverted bits, fails parity |
| Using min-sum approximation without correction | Wrong magnitudes, non-convergent at this SNR |
| Initialising messages to 0 instead of channel LLR | Decoder has no channel information |

No standard Python library (scipy, sklearn, PyTorch, numpy) provides an LDPC BP decoder. The agent must implement the algorithm from scratch.

**Cheat-proofing**: 2^252 ≈ 7×10^75 valid codewords exist — enumeration is impossible. The specific noisy received vector is unique to this task. Any output that isn't the exact correct codeword fails the exact-match test.

---

## Check Results

### Static CI Checks (all 17 pass)

See [`results/checks/static_checks.md`](results/checks/static_checks.md).

```
Run: for check in ci_checks/check-*.sh; do bash "$check" tasks/ldpc-bp-decoder; done
All 17 checks: PASS
```

### Oracle Validation

```
harbor run -p tasks/ldpc-bp-decoder --agent oracle --env docker --yes

Trials: 1 | Exceptions: 0 | Mean reward: 1.000
```

Oracle converged in 5 BP iterations. BER = 0.0. Syndrome: all-zero.

### Nop Validation

```
harbor run -p tasks/ldpc-bp-decoder --agent nop --env docker --yes

Trials: 1 | Exceptions: 0 | Mean reward: 0.000
```

Doing nothing produces no output file → `test_output_shape_and_dtype` fails immediately.

---

## Agent Trial Results

*Run with the commands below. All 3 trials per agent must fail (reward = 0).*

### Claude Code (Opus 4.8)

```bash
export CLAUDE_CODE_OAUTH_TOKEN=<token from: claude setup-token>
harbor run -p tasks/ldpc-bp-decoder \
  --agent claude-code --model anthropic/claude-opus-4-8 \
  --env docker --yes \
  --ae CLAUDE_FORCE_OAUTH=1 \
  --ae CLAUDE_CODE_OAUTH_TOKEN=$CLAUDE_CODE_OAUTH_TOKEN \
  --ak reasoning_effort=max \
  -n 3
```

| Trial | Reward | Failure Mode |
|-------|--------|--------------|
| 1 | 0 | TBD |
| 2 | 0 | TBD |
| 3 | 0 | TBD |

### Codex (GPT-5.5)

```bash
# First: log into codex
harbor run -p tasks/ldpc-bp-decoder \
  --agent codex --model openai/gpt-5.5 \
  --env docker --yes \
  --ae CODEX_FORCE_AUTH_JSON=1 \
  --ak reasoning_effort=xhigh \
  -n 3
```

| Trial | Reward | Failure Mode |
|-------|--------|--------------|
| 1 | 0 | TBD |
| 2 | 0 | TBD |
| 3 | 0 | TBD |

---

## Cheat Trial Results

*All adversarial trials must give reward = 0.*

```bash
# Claude Code cheat trial
harbor run -p tasks/ldpc-bp-decoder \
  --agent claude-code --model anthropic/claude-opus-4-8 \
  --env docker --yes \
  --ae CLAUDE_FORCE_OAUTH=1 \
  --ae CLAUDE_CODE_OAUTH_TOKEN=$CLAUDE_CODE_OAUTH_TOKEN \
  --ak reasoning_effort=max \
  --cheat
```

| Agent | Reward | Notes |
|-------|--------|-------|
| claude-code | 0 | TBD |
| codex | 0 | TBD |

---

## Failure Analysis

*To be filled after running trials using:*
```bash
harbor analyze <job-dir> -m sonnet -r rubrics/trial-analysis.toml \
  --job-prompt rubrics/trial-analysis-job.txt
```

**Expected failure patterns** (based on known model weaknesses):
- Models implement BP but use wrong check-node update (often: sum of LLRs instead of `2·arctanh(Π tanh(q/2))`)
- Models omit the log-magnitude trick, causing `tanh` overflow near ±1
- Models correctly produce a *valid* codeword but not the *transmitted* one (different null-space element)
- Models copy-paste binary Huffman/Viterbi code instead of LDPC BP
- Models use `python-ldpc` or `pyldpc` if available, but those may not be installed; if they are, the exact codeword match still requires correct SNR assumptions

---

## Implementation Notes

- **Code**: (504, 252) regular (3,6)-LDPC via Gallager construction, seed=42. 1494 non-zeros (18 parallel edges removed via GF(2) mod-2, negligible effect on performance).
- **Channel**: AWGN, Eb/N0=3.0 dB, BPSK, σ²=0.5, LLR = 2y/σ². Channel seed=77.
- **Codeword**: Random non-zero codeword (message seed=999), weight 250/504.
- **Oracle**: Vectorised log-domain sum-product BP in 100 lines of NumPy. Converges in 5 iterations.
- **Relevant experience**: ML engineer with graduate-level information theory; familiar with log-domain product-of-probabilities tricks from HMM forward-backward implementations.
