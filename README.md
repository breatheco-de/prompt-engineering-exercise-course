<!-- hide -->
<div align="center">

# Prompt Engineering Course for Beginners

[![Course certified by 4Geeks Academy](https://img.shields.io/badge/certified%20by-4Geeks%20Academy-2563eb)](https://4geeks.com/en/interactive-exercise/prompt-engineering-exercise-course)
[![Autograded with LearnPack](https://img.shields.io/badge/autograded%20with-LearnPack-2563eb)](https://learnpack.co/)
[![Open in GitHub Codespaces](https://img.shields.io/badge/open%20in-Codespaces-fb5a1f)](https://codespaces.new/breatheco-de/prompt-engineering-exercise-course)

🇪🇸 [Leer este README en español](https://github.com/breatheco-de/prompt-engineering-exercise-course/blob/HEAD/README.es.md)

</div>
<!-- endhide -->

This course teaches prompt engineering through 14 LearnPack steps: 7 short readings and 7 hands-on challenges. You rewrite the prompt stored in a `prompt.txt` file, and a Llama 3.3 70B model running on Groq grades it, replying `GOOD_PROMPT` or `BAD_PROMPT` with written feedback. It covers detailed instructions, expert roles, delimiters, zero/one/few-shot examples and context to prevent hallucinations. Around 5 hours, no prior knowledge required, in English and Spanish.

<!-- hide -->
## 📋 About this tutorial

- **Difficulty:** beginner, no programming or AI background needed
- **Estimated duration:** 5 hours
- **Steps:** 14 exercise folders (7 readings, 7 auto-graded challenges)
- **Technologies:** prompt engineering, generative AI, Groq API, Python
- **Grading:** automatic and isolated, powered by `llama-3.3-70b-versatile`
- **Languages:** English and Spanish, every step has both versions
- **Runs on:** GitHub Codespaces, VS Code with the LearnPack extension, or any local terminal
<!-- endhide -->

## 🎯 What will you learn?

- The vocabulary you need before writing a single prompt: what separates artificial intelligence, generative AI and a model (GPT-4, DALL·E, Llama, Gemini).
- What a prompt and an output are, and the four levers that change the result: clear instructions, expert roles, context and examples.
- How to turn a vague request into a detailed one by naming structure, tone, length and target audience — the difference between "write a story about entrepreneurship" and a 300-word brief with a named character and an intended emotion.
- How to make a model answer as a specialist, using the pattern "You are a medical expert with 20 years of experience in cardiology".
- How to isolate the text a model must operate on with delimiters — quotes, triple quotes, brackets, braces, parentheses or angle brackets — so instructions never get mistaken for content.
- The real difference between zero-shot, one-shot, few-shot and many-shot prompting, and why 2 or 3 examples are usually enough for a large language model.
- What a hallucination is, why it happens, and how pasting the source material into the prompt makes it disappear.
- How to create a Groq API key and store it safely in a `.env` file instead of hardcoding it.

## 👀 What will you build?

Seven of the fourteen steps are graded challenges. In each one you edit `prompt.txt` and an AI evaluator checks it against a written list of requirements:

1. **Store your API key** — run the provided script, paste your Groq key, and it gets written into a `.env` file at the project root. The test simply verifies that the file contains `GROQ_API_KEY=`.
2. **Your first prompt** — get the AI to write a story about entrepreneurship. The evaluator only accepts prompts that describe the characters, the scene and at least one extra element.
3. **A 200-character tweet** — refine "Write a tweet about digital marketing" until it specifies the tone, explicitly asks for hashtags, and states the 200-character limit.
4. **A structured medical history** — supply an example of the medical record you want and instruct the model to act as a healthcare professional. Both conditions are checked.
5. **Fix a broken translation prompt** — the starter prompt is ambiguous and the model ends up translating its own instructions. Wrap the exact text in delimiters so only that text gets translated.
6. **A readable product catalogue** — turn three messy product descriptions into a clean bulleted list. Your prompt needs context, delimiters and at least one example of the desired output format.
7. **The Google algorithm leak** — the default prompt hallucinates because the model never saw the news. Paste the context inside delimiters and ask for a sarcastic analysis of what happened.

The remaining seven steps are short readings: a welcome page plus one reading per technique, each placed right before you practice it — generative AI basics, what prompting is, acting as an expert, delimiters, shots, and context versus hallucinations.

## 🎓 What do you need before starting?

- **No prior knowledge.** The course is explicitly built for people who have never written a prompt beyond a chat message, and it never asks you to write code.
- **A Groq account.** The course uses [Groq](https://console.groq.com/playground) for its speed and its no-cost tier for developers testing the platform. You create your own API key at [console.groq.com/keys](https://console.groq.com/keys) during step 2.
- **A browser**, if you run the course in GitHub Codespaces. Nothing else to install.
- **Node.js, Python and VS Code**, only if you prefer to run it on your own machine. The two Python dependencies the course installs are `python-dotenv` and `groq`.

## ✅ How does the automatic grading work?

Grading is set to `isolated`, so each exercise is checked on its own, and you can retry as many times as you want.

Six of the seven graded steps work the same way. Your `prompt.txt` is sent to `llama-3.3-70b-versatile` through the Groq API, together with an evaluator system prompt that spells out the requirements for that specific exercise. If your prompt satisfies all of them, the model answers with `GOOD_PROMPT` and the test passes. If it does not, it answers `BAD_PROMPT`, explains which requirement is missing, and suggests an example prompt that would work.

Two sanity checks run before the AI evaluation in each of those six steps: `prompt.txt` must exist, and its content must be a string longer than 10 characters.

The full feedback is saved as a markdown report inside `.learn/reports/`, in a folder named after the exercise, so you can read the reasoning even after the terminal output scrolls away. The evaluator is instructed to answer in the same language you wrote your prompt in, so a prompt written in Spanish gets feedback in Spanish.

The remaining graded step, the API key one, does not call the AI at all: it just reads your `.env` file and checks that `GROQ_API_KEY` is set.

## 💡 What mistakes should you avoid?

- **Editing the wrong file.** The tests read `prompt.txt` inside the exercise folder and nothing else. Changing the README or the helper scripts will not make a test pass.
- **Leaving the starter prompt untouched.** The default in the first challenge is literally "Write a story about an entrepreneur." — it is designed to fail so you can see the difference.
- **Satisfying only part of the checklist.** The tweet exercise requires three things at once: tone, hashtags and the 200-character length. Two out of three still returns `BAD_PROMPT`.
- **Giving the role but not the example.** In the medical history exercise, telling the model to act as a healthcare professional is only half the requirement — the evaluator also looks for an example of the record structure you want.
- **Skipping delimiters.** Three of the challenges check for them explicitly. Any style works — `"` `'` `[ ]` `{ }` `( )` `< >` or triple quotes — what fails is using none.
- **Running a graded test before saving your key.** The shared helper builds the Groq client from the `GROQ_API_KEY` environment variable, so without it no prompt can be evaluated.
- **Trusting the output blindly.** The course warns about it right where you write your first story prompt: generative AI can produce low-quality results, and a human still has to review and improve them.

## ❓ Frequently asked questions

### Do I need to know how to code to learn prompt engineering here?

No. Every challenge is solved by writing plain text into a `prompt.txt` file. Python is only used behind the scenes to send your prompt to the model and check the answer, and you never have to modify that code.

### Which AI model does this course use, and does it cost money?

It uses `llama-3.3-70b-versatile` through the Groq API. The course picked Groq for its speed and because it offers no-cost usage for developers testing the platform; you generate your own key, so check Groq's current limits before running hundreds of attempts.

### Can I take the course in Spanish?

Yes. Every step ships a `README.md` and a `README.es.md`, and the AI evaluator is explicitly instructed to reply in the same language your prompt is written in. You can write your prompts in Spanish and get your feedback in Spanish.

### How long does it take to finish?

The course is estimated at 5 hours across 14 steps. The readings are short; most of the time goes into rewriting prompts until the evaluator accepts them, which is the point of the exercise.

### What happens when a test fails?

You get a `BAD_PROMPT` verdict with a breakdown of which requirements were met and which were not, plus a suggested example prompt. The same feedback is stored as a markdown report under `.learn/reports/`. Edit your prompt and run the test again — there is no attempt limit.

### Can I reuse or republish this material?

The repository is public and taking the course costs nothing, but it does not ship a LICENSE file, so no explicit reuse or redistribution rights are granted. The prompts you write are yours. If you want to use the content elsewhere, open an issue and ask the maintainers first.

<!-- hide -->
## 📝 Related tutorials

- [Practical Prompt Engineering Mastery](https://4geeks.com/en/interactive-exercise/practical-prompt-engineering-mastery) — the next step once you master the basics covered here.
- [AI Concepts: An Exploration Inside AI](https://4geeks.com/en/interactive-exercise/ai-concepts-an-exploration-inside-ai) — how models actually work under the hood.

## 🚀 How to start

The fastest path is GitHub Codespaces: no installation, everything runs in the cloud.

1. Open [the repository](https://github.com/breatheco-de/prompt-engineering-exercise-course) and click the **Fork** button in the top right corner.

    ![Location of the Fork button in the top right corner of the GitHub repository page for the prompt engineering course](https://raw.githubusercontent.com/breatheco-de/prompt-engineering-exercise-course/main/.learn/assets/how-to-fork.png)

2. Confirm the fork. You can rename the copy if you want; the exercises work the same.

    ![GitHub fork dialog showing the owner and repository name fields before creating your own copy of the course](https://raw.githubusercontent.com/breatheco-de/prompt-engineering-exercise-course/main/.learn/assets/fork-modal.png)

3. In your new repository, click the green **Code** button.

    ![The green Code button on a GitHub repository, used to open the clone and Codespaces menu](https://raw.githubusercontent.com/breatheco-de/prompt-engineering-exercise-course/main/.learn/assets/code-button.png)

4. Switch to the **Codespaces** tab and click **Create codespace on main**. Wait for the container to build and LearnPack will open the first exercise automatically.

    ![Codespaces tab of the GitHub Code menu with the button that creates a new cloud development environment for the course](https://raw.githubusercontent.com/breatheco-de/prompt-engineering-exercise-course/main/.learn/assets/create-codespace.png)

5. On the second step you will be asked for a Groq API key. Create one in the [API Keys section of the Groq console](https://console.groq.com/keys) and paste it when the terminal asks.

    ![Groq console API Keys page with the Create API Key button used to generate the secret key required by the course](https://raw.githubusercontent.com/breatheco-de/prompt-engineering-exercise-course/main/.learn/assets/groq-keys.png)

> 💡 Shortcut: [open the course in Codespaces](https://codespaces.new/breatheco-de/prompt-engineering-exercise-course) directly, without forking first.

## 💻 Local installation

If you prefer your own machine, install [Node.js](https://nodejs.org/), [Python](https://www.python.org/) and [VS Code](https://code.visualstudio.com/) first, then:

1. Install LearnPack globally:

    ```bash
    npm install -g @learnpack/learnpack
    ```

2. Install the [LearnPack extension](https://marketplace.visualstudio.com/items?itemName=learn-pack.learnpack-vscode) from the Extensions panel in VS Code.

3. Clone the repository and enter the folder:

    ```bash
    git clone https://github.com/breatheco-de/prompt-engineering-exercise-course.git
    cd prompt-engineering-exercise-course
    ```

4. Start the course:

    ```bash
    learnpack start
    ```

LearnPack installs whatever else it needs on its own. If you would rather run everything inside Docker, the repository also ships a [guide to building your own local Codespace](https://github.com/breatheco-de/prompt-engineering-exercise-course/blob/HEAD/howTo-Local-Codespace/README_LocalCodespace.md).

## 📚 How the exercises are organized

All the content lives in [the `exercises` folder](https://github.com/breatheco-de/prompt-engineering-exercise-course/tree/HEAD/exercises). Each step is its own directory, numbered so LearnPack can order them, and readings are interleaved with challenges: the reading `01-what-is-prompting` is followed by the graded step `01.1-obtain-api-key`.

Inside a folder you will find:

- `README.md` and `README.es.md` — the instructions in both languages.
- `prompt.txt` — the file you edit; it holds the prompt sent to the model.
- `test.py` — present only in graded steps; it runs the AI evaluation.
- `solution.hide.txt` — an accepted answer, available in a couple of the harder challenges.

Shared code lives in `utils/prompt.py`, which builds the Groq client, calls the model and writes the feedback reports. Course metadata such as the title, duration and difficulty is declared in [`learn.json`](https://github.com/breatheco-de/prompt-engineering-exercise-course/blob/HEAD/learn.json).

## 🤝 Contributors

Found a typo, a broken test or a lesson that could be clearer? Open an [issue](https://github.com/breatheco-de/prompt-engineering-exercise-course/issues) or send a pull request — improvements to the exercises and translations are especially welcome. Thanks to [everyone who has contributed](https://github.com/breatheco-de/prompt-engineering-exercise-course/graphs/contributors) so far.
<!-- endhide -->
