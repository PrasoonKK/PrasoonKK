<img src="./assets/header.svg" width="100%" alt="PRASOON, with each letter drawn as one of the projects below.">

# Hi, I'm Prasoon

I build AI systems that keep working when things break, and I test whether claims about AI hold up. I'm studying computer science and AI at Manipal Institute of Technology, Bengaluru, class of 2028.

[Things I build](#things-i-build) &nbsp;&nbsp; [Questions I test](#questions-i-test) &nbsp;&nbsp; [Contact](#contact)

## Things I build

### Omnibus

<a href="https://github.com/PrasoonKK/omnibus"><img src="./assets/omnibus.svg" width="100%" alt="Animation: a bus with four seats answers six people, one word each at every step. Ben finishes and gets off, so Eli takes the seat, then Fay. Nobody else has to stop."></a>

An engine that runs a language model and answers many people at once, written from scratch in PyTorch. It works like a bus: when a short answer is done, the next person takes the seat.

With 64 people on one GPU, half of them see their first word within 0.04 seconds. Hugging Face, answering in groups, takes 5.5 seconds. vLLM, a widely used engine built for speed, still writes about four times faster overall, and the README looks at why.

**[Watch the video and read the code](https://github.com/PrasoonKK/omnibus)**. Built with Python, PyTorch and FastAPI.

### LLM Gateway

<a href="https://github.com/PrasoonKK/llm-gateway"><img src="./assets/gateway.svg" width="100%" alt="Animation: messages travel from your app to Groq. Groq goes quiet, so the cable swings to Gemini and the messages keep flowing."></a>

One address for your app, three AI providers behind it. In a load test with simulated providers, the first one broke for 10 seconds and all 850 messages were still answered. The next provider took over in 1.15 seconds.

**[Cut the line yourself in the live demo](https://llm-gateway-u1en.onrender.com)** or [read the code](https://github.com/PrasoonKK/llm-gateway). The demo sleeps when nobody is using it, so the first visit can take a minute.

Built with Python, FastAPI, Postgres, Redis and Docker.

### Fitness tracker

<a href="https://prasoonkk.github.io/fitness-tracker/"><img src="./assets/fitness-tracker.svg" width="100%" alt="Animation: each time a bench press set is ticked off, plates slide onto a barbell: 60, 80, then 100 kilograms, a new record."></a>

A gym and calorie tracker for your phone that also works on a laptop. There is no account to create and no ads. Your data stays on your device, and you can sync it through your own Google Drive if you want.

**[Open the app](https://prasoonkk.github.io/fitness-tracker/)** or [read the code](https://github.com/PrasoonKK/fitness-tracker). Built with TypeScript and React.

### Zero

<a href="https://github.com/PrasoonKK/zero"><img src="./assets/zero.svg" width="100%" alt="Pixel art animation: a little character shaped like a zero lives in a laptop, collects a question and gives an answer while the cloud outside sleeps."></a>

A desktop AI assistant for Windows. The AI model runs on your own computer, so there is no subscription. Cloud models and online voices are optional, and off until you turn them on. [Read the code](https://github.com/PrasoonKK/zero). Built with TypeScript, Electron and Ollama.

## Questions I test

### Can you tell from the inside when an AI is making things up?

<a href="https://github.com/PrasoonKK/bluff-light"><img src="./assets/bluff-light.svg" width="100%" alt="Animation: a lighthouse stays dark for a boat that knows the answer and lights up for one that makes it up, but it also lights up for one that is only unfamiliar."></a>

**Not cleanly.** The detector ranked wrong answers above right ones about 89% of the time, but further checks showed it also reacts to things that are just unfamiliar. A detector can score well and still measure the wrong thing.

[Report](https://github.com/PrasoonKK/bluff-light/blob/main/report.ipynb) and [code](https://github.com/PrasoonKK/bluff-light)

### Can an AI that reads the news predict markets?

<a href="https://github.com/PrasoonKK/llm-news-agent-null-result"><img src="./assets/news-agent.svg" width="100%" alt="Animation: under a newspaper headline, a robot shrugs at the news and only sometimes points up or down. It shrugs 17 times in 20 calls."></a>

**I found no evidence that this one can.** I logged 230 predictions before their outcomes existed. The agent said "neutral" 85% of the time, and its accuracy (39.6%) matched always saying "neutral" (40.0%).

[Paper](https://ssrn.com/abstract=7673658), [archived study](https://doi.org/10.5281/zenodo.23686871), [data and code](https://github.com/PrasoonKK/llm-news-agent-null-result)

### How well can we detect AI-generated images?

<a href="https://github.com/PrasoonKK/aigi-slr-data"><img src="./assets/image-review.svg" width="100%" alt="Animation: a magnifying glass sweeps over 473 tiny photos, one per paper found. Most drop away in two rounds, leaving 99."></a>

**A systematic review of 99 studies**, with Aryan Jha and Soumyalatha Naveen. Every screening decision and all 197 reported results are open to check.

[Archived data](https://doi.org/10.5281/zenodo.23720518) and [scripts](https://github.com/PrasoonKK/aigi-slr-data)

## Contact

I'm looking for internships in AI/ML, software engineering and AI research, in India or the U.S.

[prasoonkashyapoff@gmail.com](mailto:prasoonkashyapoff@gmail.com) &nbsp;&nbsp; [LinkedIn](https://www.linkedin.com/in/prasoon-kashyap-28b89822a) &nbsp;&nbsp; [Résumé (PDF)](./PrasoonKashyap_Resume.pdf)
