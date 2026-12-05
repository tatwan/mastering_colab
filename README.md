# Mastering Google Colab: projects

Projects your laptop cannot run, made possible by a Google Colab GPU. Each one is a self-guided notebook for people
who code in Python and want to make good use of a paid Colab balance: you learn a new idea (quantization, adapters,
diffusion, speech recognition, GPU dataframes, training a transformer, agents, multimodal models), run it end to end
on Colab, and finish with ideas to take it further. The projects are independent: pick any one, in any order.

Each project also practises the habits that keep Colab work cheap and safe: checking that a model fits the card
before loading it, checking that the GPU did the work, saving checkpoints to Drive, keeping keys in Secrets, sharing
a result and costing a job in compute units.

## The projects

| Project | What you do | Card | Keys |
|---|---|---|---|
| 01 How to run an open chat model your laptop cannot load | Fit-check an 8B and a 27B model, load them at the precision that fits, share the chat | T4, then L4 | none |
| 02 How to group 100 million rows with the same pandas code | Time the same pandas code on the CPU and the GPU and catch a silent fallback | L4, High-RAM | none |
| 03 How to train a small language model from scratch | Train a tiny transformer on a book and watch it learn | T4 | none |
| 04 How to teach a small open model a new style with an adapter | Fine-tune with QLoRA, stop and resume from Drive | T4 | none |
| 05 How to make an image model draw your own subject | Train a LoRA on photos of one object and share the generator | L4 | none |
| 06 How to transcribe and search a podcast season | Transcribe hours of audio, fix a failure with Gemini, search by word | T4, then L4 | none |
| 07 How to ask questions of a dataset with the Data Science Agent | Correct an agent's plan, check its answer, share a dashboard | CPU | none |
| 08 How to point Gemini at a folder of photos, receipts or PDFs | Turn files into a table you can check | CPU | Gemini API key |

The projects are being written; each row becomes a link when its folder exists. Each project's README states the
compute units our run used.

## Setup

Every project runs on Google Colab.

1. Open the project's README and click **Open in Colab**.
2. Choose the card the README names: **Runtime → Change runtime type**.
3. Add the keys the project needs in the **Secrets** panel (the key icon on the left), and switch on notebook access:
   `GEMINI_API_KEY` for the Gemini API. An optional `HF_TOKEN` raises Hugging Face download limits; no project needs it.
4. Check your compute-unit balance in the resources panel before a GPU project, and disconnect the runtime when you
   stop (**Runtime → Disconnect and delete runtime**).

## How to read a project

Each project is a guided notebook. Read the markdown even when you skip code: it says why each step is there, what
the output means and what it does not prove. Each project ends with what you can do now, a short challenge and
resources.
