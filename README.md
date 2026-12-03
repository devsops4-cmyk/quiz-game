# Quiz Game

Quiz Game is a Python terminal application for practicing **Python, Go, AWS, or Java**. Choose a topic and the number of multiple-choice questions you want. Groq generates a quiz for that topic, and the game presents it in order of increasing difficulty. Each question has three options and is worth one point.

## Setup

You need Python 3, an internet connection, and a [Groq API key](https://console.groq.com/keys). From the project directory, create a virtual environment and install the Groq SDK.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install groq
```

Set your key in the same terminal session and start the game. The commands below are for Bash.

```bash
read -rsp "Groq API key: " GROQ_API_KEY
echo
export GROQ_API_KEY
python quiz.py
```

## How to play

1. Enter a topic. Topic names are case-insensitive.
2. Enter a whole number from **1 to 30**.
3. Answer each question with **A**, **B**, or **C**. Lowercase letters and surrounding spaces are accepted. Invalid input repeats the current prompt.
4. Read the feedback after each answer. The game reveals the correct choice after a wrong answer and shows your score, percentage, and result at the end.

You can cancel the quiz with **Ctrl+C** or end input with **Ctrl+D** in Bash.

### Difficulty progression

| Level | What it tests |
| --- | --- |
| Simple | Fundamentals and basic terminology |
| Medium | Applying a concept in a short scenario |
| Complex | Reasoning across multiple concepts or trade-offs |

The game divides questions as evenly as possible across the three levels and assigns extra questions to the earlier levels. A one-question quiz is simple, and a two-question quiz has one simple and one medium question. A five-question quiz has two simple, two medium, and one complex question, in that order.

### Scoring

| Percentage | Result |
| --- | --- |
| 80% or higher | Excellent |
| 50% to below 80% | Pass |
| Below 50% | Fail |

## Question generation and troubleshooting

The game uses the [GPT-OSS 120B model on Groq](https://console.groq.com/docs/model/openai/gpt-oss-120b) to generate questions for each run. It checks the response for the requested count and difficulty mix, repeated question text, and usable answer choices. It requests a fresh set once if those checks fail. The model supplies the answer key, so a generated answer can still be inaccurate.

- If the SDK is missing, activate the virtual environment and install it again.
- If the key is missing or rejected, check that `GROQ_API_KEY` is set in the same terminal and that the key is active.
- If Groq requests fail, check your internet connection and Groq account access before restarting the quiz.
- If Groq returns an invalid quiz twice, restart the game to request a new set.
