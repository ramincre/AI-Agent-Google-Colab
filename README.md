# AI Agents with Google Colab

A hands-on companion to Microsoft's [AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners). Each lesson starts with a plain-language explanation, then gives you code to run, an output to check, and a short exercise.

## Start here

| Lesson | Build | Notebook |
| --- | --- | --- |
| 01 · Your first agent | A lab assistant that looks up a measurement and explains the result | [Lesson 1](lessons/01-first-agent/lesson-01-first-agent.ipynb) |

1. [Open Lesson 1 in Google Colab](https://colab.research.google.com/github/ramincre/AI-Agent-Google-Colab/blob/main/lessons/01-first-agent/lesson-01-first-agent.ipynb).
2. Connect to the default CPU runtime and run Sections 1–3 in order. The first exercise uses only Python's standard library.
3. Run Section 4 to let a small Qwen model choose the tool. Colab downloads the model from Hugging Face and runs it inside the notebook session. This lesson needs no Azure account, API key, or GPU. The first model download is about 1 GB.

If you have a local copy of the notebook, open [Google Colab](https://colab.research.google.com/) and select **File → Upload notebook**.

The lab readings are fictional. You can complete Lesson 1 without signing up for a model service. Save a copy of the notebook in Drive if you want to keep your edits.

## Credits and license

The lesson follows the learning goals of Microsoft's [Introduction to AI Agents](https://github.com/microsoft/ai-agents-for-beginners/tree/main/01-intro-to-ai-agents), with an original lab example and a Colab setup. Microsoft's course is available under the MIT license. This repository's code and lesson text are also [MIT-licensed](LICENSE). The separately downloaded [Qwen model](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct) has its own Apache 2.0 license.
