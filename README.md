# Nano-R1

### Fine-Tuning Qwen2.5-3B-Instruct with GRPO for Mathematical Reasoning

![Python](https://img.shields.io/badge/python-3.11%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![License](https://img.shields.io/badge/license-Apache_2.0-red?style=for-the-badge&logo=apache&logoColor=white)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-Deployed-yellow?style=for-the-badge&logo=huggingface&logoColor=yellow)](https://huggingface.co/Akshint47/Nano_R1_Model)

This repository contains code for fine-tuning **Qwen2.5-3B-Instruct** with **GRPO (Group Relative Policy Optimization)** on the **GSM8K** dataset. The goal is to improve the model's ability to solve grade-school math word problems by reasoning step by step, using reinforcement learning with custom reward functions instead of labeled reasoning traces.

## 🚀 Model

The fine-tuned model is available on Hugging Face:

🔗 **[Akshint47/Nano_R1_Model](https://huggingface.co/Akshint47/Nano_R1_Model)**

The repo contains the merged 16-bit weights, tokenizer files, and the LoRA adapter.

## ✨ Features

- **Efficient fine-tuning:** Unsloth and LoRA keep GPU memory low enough for a single T4.
- **Custom reward engineering:**
  - Correctness: does the extracted answer match the ground truth?
  - Format adherence: is the response in the required XML structure?
  - Integer validation: is the final answer a whole number?
  - XML completeness: partial credit for each correct tag.
- **vLLM integration:** fast generation during training.
- **GSM8K focus:** optimized for mathematical word problems.

## 📁 Repository Structure

| File | Description |
|---|---|
| `nano_r1_model.ipynb` | Full training notebook (setup, rewards, GRPO training, saving and pushing to the Hub) |
| `requirements.txt` | Python dependencies |
| `LICENSE` | Apache 2.0 |

## 🛠️ Setup & Usage

**Easiest option:** open `nano_r1_model.ipynb` in Google Colab and select a GPU runtime (T4 or better).

**Local setup:**

```bash
git clone https://github.com/Akshint0407/Nano-R1.git
cd Nano-R1
pip install -r requirements.txt
jupyter notebook nano_r1_model.ipynb
```

**Hardware:** a GPU with 16 GB VRAM or more (e.g. NVIDIA T4, A10G) and CUDA 12.x.

### Hugging Face token

Pushing the model to the Hub needs a Hugging Face access token with **write** access. Create one at [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens).

Never paste the token into the notebook. In Colab, store it under **Secrets** (key icon in the sidebar) and read it like this:

```python
from google.colab import userdata
from huggingface_hub import login

login(token=userdata.get("HF_TOKEN"))
```

## ⚙️ Training Configuration

| Setting | Value |
|---|---|
| Base model | `Qwen/Qwen2.5-3B-Instruct` (4-bit via Unsloth) |
| Method | GRPO with LoRA (rank 64, alpha 64) |
| Dataset | [GSM8K](https://huggingface.co/datasets/openai/gsm8k) (train split) |
| Max sequence length | 1024 |
| Max prompt / completion length | 256 / 200 tokens |
| Generations per prompt | 8 |
| Learning rate | 5e-6 (cosine schedule, 10% warmup) |
| Optimizer | `adamw_8bit` |
| Training steps | 150 <!-- update to match your latest run --> |

The model is trained to answer in this format:

```
<reasoning>
...step-by-step reasoning...
</reasoning>
<answer>
...final number...
</answer>
```

## 🏆 Reward Functions

| Reward | Max score | What it checks |
|---|---|---|
| `correctness_reward_func` | 2.0 | Extracted answer equals the GSM8K answer |
| `int_reward_func` | 0.5 | Extracted answer is a whole number |
| `strict_format_reward_func` | 0.5 | Exact XML layout, including newlines |
| `soft_format_reward_func` | 0.5 | `<reasoning>` then `<answer>` blocks present |
| `xmlcount_reward_func` | 0.5 | Partial credit per correct tag, small penalty for extra text |

GRPO samples 8 responses per question, scores each with these functions, and updates the model toward the responses that scored higher than the group average.

## 📊 Results

<!-- Add your reward curve screenshot here, e.g.: ![Reward curve](images/reward_curve.png) -->

<!-- Fill in after evaluating on held-out GSM8K test questions:

| Model | GSM8K accuracy | Format compliance |
|---|---|---|
| Qwen2.5-3B-Instruct (base) | XX% | XX% |
| Nano-R1 (this repo) | XX% | XX% |
-->

## 💬 Using the Model

```python
from unsloth import FastLanguageModel

model, tokenizer = FastLanguageModel.from_pretrained(
    "Akshint47/Nano_R1_Model",
    max_seq_length=1024,
    load_in_4bit=True,
)
FastLanguageModel.for_inference(model)

system_prompt = """
Respond in the following format:
<reasoning>
...
</reasoning>
<answer>
...
</answer>
"""

messages = [
    {"role": "system", "content": system_prompt},
    {"role": "user", "content": "Natalia sold clips to 48 of her friends in April, and then she sold half as many clips in May. How many clips did Natalia sell altogether in April and May?"},
]

inputs = tokenizer.apply_chat_template(
    messages, add_generation_prompt=True, return_tensors="pt"
).to("cuda")

outputs = model.generate(input_ids=inputs, max_new_tokens=256)
print(tokenizer.decode(outputs[0][inputs.shape[-1]:], skip_special_tokens=True))
```

## ⚠️ Limitations

- Trained only on GSM8K-style arithmetic word problems, so it may not generalize to other kinds of reasoning.
- A short GRPO run improves format following more reliably than it improves raw accuracy.
- Like any language model, it can produce confident but wrong answers.

## 🙏 Acknowledgments

- [Unsloth](https://github.com/unslothai/unsloth) for training optimizations
- [Hugging Face](https://huggingface.co/) for models, TRL and hosting
- [vLLM](https://github.com/vllm-project/vllm) for fast inference
- [OpenAI](https://huggingface.co/datasets/openai/gsm8k) for the GSM8K dataset
- [DeepSeek-R1](https://arxiv.org/abs/2501.12948) for the inspiration

## 🤝 Contributing

Contributions are welcome. Please open an issue or pull request for bug fixes, additional reward functions, or evaluation scripts.

## 📜 License

Licensed under the **Apache License 2.0**. See [LICENSE](LICENSE) for details.
