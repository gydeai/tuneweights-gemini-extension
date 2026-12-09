# Tuneweights for Gemini CLI

Fine-tune an open-weight model (Qwen3, Llama, Gemma) on your data with LoRA, from Gemini CLI.
[Tuneweights](https://tuneweights.com/?ref=gemini) checks your dataset, trains on managed GPUs, compares the result
with the base model, and gives back a standard PEFT adapter.

```bash
gemini extensions install https://github.com/gydeai/tuneweights-gemini-extension
```

Needs [uv](https://docs.astral.sh/uv/). Then ask Gemini, for example: "check data.jsonl for fine-tuning, then train
Qwen3-8B on it with a $5 limit".

- Tools: `check_dataset` (runs locally, uploads nothing), `write_sample_dataset`, `login`, `start_training`,
  `job_status`, `list_jobs`, `download_adapter`, `deploy_to_portweights`, `cancel_job`.
- Training is paid (the first job is free). `start_training` needs a spending limit, and the skill tells the agent to
  get your yes first.
- Sign-in is through your browser: the agent shows a code and you approve it.

Datasets you train on are uploaded to tuneweights.com and kept until you delete them.
[Privacy](https://tuneweights.com/privacy) · [Terms](https://tuneweights.com/terms) ·
[Docs](https://tuneweights.com/docs) · Also for [Claude Code and Codex](https://github.com/gydeai/agent-plugins).
MIT licence. Made by [Gyde](https://gyde.ai).
