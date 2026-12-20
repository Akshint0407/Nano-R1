# Nano-R1

### Fine-Tuning Qwen2.5-3B-Instruct with GRPO for Mathematical Reasoning

![Python](https://img.shields.io/badge/python-3.11%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![License](https://img.shields.io/badge/license-Apache_2.0-red?style=for-the-badge&logo=apache&logoColor=white)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-Model-yellow?style=for-the-badge&logo=huggingface&logoColor=yellow)](https://huggingface.co/Akshint47/Nano_R1_Model)
[![Open Evaluation In Colab](https://img.shields.io/badge/Colab-Run_the_evaluation-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/Akshint0407/Nano-R1/blob/main/nano_r1_evaluation.ipynb)

Nano-R1 is **Qwen2.5-3B-Instruct fine-tuned with GRPO (Group Relative Policy Optimization)** on the GSM8K training set. Instead of learning from labeled reasoning traces, the model samples several answers per question and is rewarded by custom reward functions for correct answers and for following an XML reasoning format.

## 📊 Results

On the **full GSM8K test set (1,319 questions)**, fine-tuning improves accuracy by **+10.3 points**.

![GSM8K accuracy: base vs. fine-tuned](images/results_accuracy.png)

| Model | Accuracy (strict) | 95% CI | Accuracy (lenient\*) |
|---|---|---|---|
| Qwen2.5-3B-Instruct (base) | 72.3% | ±2.4 | 73.4% |
| **Nano-R1 (this repo)** | **82.6%** | ±2.0 | **83.2%** |

- **Paired test on the same questions:** the fine-tuned model answered 193 questions correctly that the base model missed, while the base model answered 57 correctly that the fine-tuned model missed (sign test p ≈ 2e-18).
- **Evaluation setup:** zero-shot, greedy decoding, identical system prompt for both models, both loaded in 4-bit, 512-token generation limit.
- **Strict** scoring requires the final number to appear inside `<answer>...</answer>` and match the reference. \*Lenient scoring falls back to the last number in the response when there are no answer tags.
- The token limit matters: a shorter limit cuts responses off before the answer and understates both models. At 512 tokens only 1.9% (base) and 2.5% (fine-tuned) of responses are cut off.

### Output format

| Model | Has `</answer>` | Has `</reasoning>` | Avg. response length |
|---|---|---|---|
| Base | 96.8% | 96.1% | 275 tokens |
| Nano-R1 | 97.8% | **39.3%** | 299 tokens |

The fine-tuned model almost always puts its final answer in a clean `<answer>` block, but it **often leaves out the closing `</reasoning>` tag**, typically writing `...` in its place. Accuracy is barely affected (strict and lenient scores differ by under 1 point), but any code that parses the full `<reasoning>...</reasoning><answer>...</answer>` structure will fail on many responses. Extract the answer from the `<answer>` block instead, as shown in [Using the model](#-using-the-model).

Every number above is reproduced by [`nano_r1_evaluation.ipynb`](nano_r1_evaluation.ipynb), which generates all responses from scratch.

## 🚀 Model

🔗 **[Akshint47/Nano_R1_Model](https://huggingface.co/Akshint47/Nano_R1_Model)** on Hugging Face (merged 16-bit weights, tokenizer files and the LoRA adapter).

## ✨ Features

- **Efficient fine-tuning:** Unsloth and LoRA keep GPU memory low enough for a single free-tier T4 session.
- **Custom reward engineering:** five reward functions score correctness, answer format and XML structure.
- **vLLM integration:** fast sampling during training.
- **Reproducible evaluation:** one notebook that benchmarks the base and fine-tuned models on the full test set, with confidence intervals and a paired significance test.

## 📁 Repository Structure

| File | Description |
|---|---|
| `nano_r1_model.ipynb` | Training notebook: setup, reward functions, GRPO training, saving and pushing to the Hub |
| `nano_r1_evaluation.ipynb` | Evaluation notebook: base vs. fine-tuned on the full GSM8K test set |
| `requirements.txt` | Python dependencies |
| `images/` | Charts used in this README |
| `LICENSE` | Apache 2.0 |

## 🛠️ Setup & Usage

**Easiest option:** open either notebook in Google Colab and select a GPU runtime (a T4 is enough). The evaluation notebook has a one-click Colab badge at the top of this README.

**Local setup** (requires a GPU with 16 GB VRAM or more and CUDA 12.x):

```bash
git clone https://github.com/Akshint0407/Nano-R1.git
cd Nano-R1
pip install -r requirements.txt
jupyter notebook nano_r1_model.ipynb
```

### Hugging Face token

Pushing a model to the Hub needs a Hugging Face access token with **write** access, created at [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens). Never paste a token into a notebook. In Colab, store it under **Secrets** (key icon in the sidebar) and read it like this:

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
| Training steps | 150 |
| Generations per prompt | 8 |
| Max prompt / completion length | 256 / 200 tokens |
| Batch size / gradient accumulation | 1 / 1 |
| Learning rate | 5e-6 (cosine schedule, 10% warmup) |
| Optimizer | `adamw_8bit` |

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

GRPO samples 8 responses per question, scores each with these functions, and updates the model toward the responses that scored above the group average.

### Known issues in the reward design

Reviewing the reward code after training showed two problems:

- **Both format rewards miss multi-line output.** `soft_format_reward_func` and `strict_format_reward_func` use regexes without `re.DOTALL`, so `.` cannot match newlines. The soft check effectively never fires on multi-line responses, and the strict check only pays out when the reasoning fits on a single line. When I inspected training logs from a later run that used this same reward code, the soft-format reward was exactly 0 at every step.
- **Nothing specifically rewards closing `</reasoning>`.** This likely explains why the fine-tuned model skips that tag in most responses: it still earns most of the reward without it.

Fixing the regexes (adding `re.DOTALL`) and rewarding the closing tag would be the first changes for a follow-up run.

## 💬 Using the model

```python
import re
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

outputs = model.generate(input_ids=inputs, max_new_tokens=512, do_sample=False)
text = tokenizer.decode(outputs[0][inputs.shape[-1]:], skip_special_tokens=True)
print(text)

# Extract the answer from the <answer> block (the model often omits </reasoning>)
match = re.search(r"<answer>\s*(.*?)\s*</answer>", text, re.S)
print("Answer:", match.group(1) if match else None)
```

## ⚠️ Limitations

- Trained and evaluated only on GSM8K-style arithmetic word problems, so it may not generalize to other kinds of reasoning.
- Closes the `</reasoning>` tag in only about 39% of responses; parse the `<answer>` block instead.
- Evaluated on one benchmark with greedy decoding; results may differ under other prompts or sampling settings.
- Training was short (150 steps), and the reward functions have the known issues listed above.
- Like any language model, it can produce confident but wrong answers.

## 🙏 Acknowledgments

- [Unsloth](https://github.com/unslothai/unsloth) for training optimizations
- [Hugging Face](https://huggingface.co/) for models, TRL and hosting
- [vLLM](https://github.com/vllm-project/vllm) for fast inference
- [OpenAI](https://huggingface.co/datasets/openai/gsm8k) for the GSM8K dataset
- [DeepSeek-R1](https://arxiv.org/abs/2501.12948) for the inspiration

## 🤝 Contributing

Contributions are welcome. Please open an issue or pull request for bug fixes, improved reward functions, or additional evaluations.

## 📜 License

Licensed under the **Apache License 2.0**. See [LICENSE](LICENSE) for details.
