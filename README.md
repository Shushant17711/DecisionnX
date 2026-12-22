# DecisionnX

Ask one chatbot about your idea and it will probably like it. DecisionnX puts the idea in front of a panel instead: an investor, an engineer, a customer, a regulator and others each judge it separately, a critic argues against it, and a chair turns the lot into one verdict with a score.

**[See two finished verdicts in the live demo →](https://shushant17711.github.io/DecisionnX/)**

![The start page, where you describe an idea and choose the panel size](images/home.jpg)

![A finished verdict with the overall score and the experts' opinions](images/verdict.jpg)

## What you get back

- **Go, Caution or No-Go**, with a score and a short summary
- What the experts agree on, and **where they disagree** and why
- A SWOT breakdown
- **A 7-day plan** of cheap experiments that test the riskiest assumptions, and a 30-day plan after that

You can attach up to 8 files (PDF, DOCX, XLSX, CSV or text) for the panel to read. Reports can be exported as PDF, HTML or CSV, and past verdicts are kept in your browser, not on a server.

## How it works

```text
idea + files → pick experts → all experts judge in parallel → chair merges → verdict
```

There are 12 built-in experts, chosen to suit the topic. The Critic is always on the panel. When the built-in experts don't cover an idea, another model call designs new ones: a crop-monitoring drone might get an agronomist and a drone engineer. Panels can have up to 30 experts.

Nobody on the panel sees anyone else's answer, so they can't simply agree with each other. Each opinion appears on screen as soon as it's ready, and one expert failing doesn't stop the rest.

## Run it yourself

The live demo only shows saved examples. To judge your own ideas you need Python 3.12+, Node.js 20+ and a free [Groq API key](https://console.groq.com/keys).

```bash
git clone https://github.com/Shushant17711/DecisionnX.git
cd DecisionnX
echo "gsk_your_key_here" > backend/groqapi
./start_dev.sh          # Windows: start_dev.bat
```

Then open <http://localhost:3000>. The first start installs everything, so it takes a while.

Key files hold one key per line and are git-ignored. You can also add `backend/nvidiaapi` and `backend/openrouterapi`; they step in if Groq fails while the verdict is being written. By estimate, a 5-expert run costs about $0.003 at Groq's list prices.

Settings, the HTTP API, model names and troubleshooting are in **[docs/REFERENCE.md](docs/REFERENCE.md)**. The thinking behind the product is in [projectDetail.md](projectDetail.md).

## Take the verdict with a pinch of salt

The experts are prompts, not people. They can get facts wrong, a vague brief gets a vague verdict, and the score is a prompt for discussion rather than a measurement. Don't use it in place of legal, medical or financial advice.

## Credits

Built by **Shushant**, **Aditya** and **Lakshit** with Next.js, Tailwind and FastAPI. Released under the [MIT License](LICENSE).
