# Self-Improving AI Code Agent (ArXivEvolution)

A small proof-of-concept agent that asks a language model to generate a Python
script, runs it, feeds the output or error back to the model for refinement,
and can pull recent arXiv papers into the prompt as inspiration.

**This is an experimental script, not a sandbox.** It writes and executes
`generated_script.py` with your user permissions. Run it in a disposable
container or VM, keep the working directory isolated, and inspect the code it
generates.

## Requirements

- Python 3.9+
- An xAI API key (the script uses the OpenAI-compatible xAI endpoint with
  `grok-2-latest` by default)
- Dependencies:

```bash
pip install openai arxiv
```

## Setup

```bash
git clone https://github.com/NullLabTests/ArXivEvolution.git
cd ArXivEvolution
export XAI_API_KEY="your-key-here"
```

To use another OpenAI-compatible provider or model, edit the `OpenAI(...)`
client configuration and `model` argument in `ArxEvo.py`.

## Run

```bash
python3 ArxEvo.py
```

The script fetches recent papers matching `"self-improving AI"`, generates an
initial script, then runs a short refinement loop. The final generated code is
printed to the console. Iteration count and model are set in
`SelfImprovingAgent.__init__`.

## Safety and limitations

- Generated code is executed locally with `subprocess.run(["python3", ...])`.
  Use an isolated environment and review the output before running it
  anywhere else.
- Output quality depends entirely on the model; runs can fail, loop, or
  produce irrelevant code.
- API calls cost money. The README's original note of roughly 1 USD per
  10 iterations was anecdotal and will vary by model and prompt.

## Files

- `ArxEvo.py` — agent loop, arXiv fetching, code generation and refinement
- `README.md` — this file

## License

MIT — see [LICENSE](LICENSE).
