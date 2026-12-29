# Vibe coding, and which AI does what

## Vibe coding

You describe what you want in normal words, the AI writes the code, you run it, and you say what to change. You go by the result (the "vibe") and don't read every line.

It's great for prototypes, personal tools and pages. Slow down and get the code checked when it touches **money, passwords or other people's data**.

## The crew

Start with a small crew. Add someone only when a job keeps coming up that nobody covers.

| Job | Who | Why |
|---|---|---|
| Plan, connect accounts, build and push code | Claude Code | It works directly in the repos and connected accounts |
| Quick, repeated jobs: rename, sort, tag, summarize | Muse Ember | Meta's small, low-cost model |
| Harder coding in the Muse terminal | Muse Spark | Meta's general reasoning model |
| Second opinion, rough ideas, caption variations | ChatGPT | A different model catches different mistakes |
| Final call on songs, spending and posting | **You** | It's your name on it |

## Open-weight models

"Open-weight" means you can download the model and run it yourself. It costs no per-use fee, but it needs a strong graphics card (GPU) for most good ones.

| Job | Look at | License note |
|---|---|---|
| Writing and coding on your own machine | Qwen family, run with Ollama | Check each model's page |
| Images | FLUX.1 schnell | Apache 2.0, commercial use allowed |
| Video clips | Wan 2.2 | Apache 2.0, commercial use allowed |

Check the license page yourself before you sell anything made with a model. Licenses differ even inside one family. To see what your computer can handle, run `nvidia-smi` (graphics card) and `free -h` (memory).

## Muse terminal: first commands

1. `/models` (or `/model`): pick the brain. Choose Spark to think, Ember for quick jobs.
2. `/plan`: have it write a plan and wait for your yes before it changes anything.
3. `/permissions`: choose what it may do without asking.
4. `/compact`: shrink a long chat when it gets slow or forgetful.
5. `/resume`: reopen an earlier session.

Model names ending in `-contributor` may use what you type to improve Meta's products. Use the standard version for unreleased music, contracts or anything private.
