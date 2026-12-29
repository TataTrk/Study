# Quiz CLI

An interactive terminal quiz game for learning JavaScript and programming fundamentals.

## Overview

Quiz CLI is a Node.js command-line application that loads quiz questions from a local JSON file. Choose a topic and quiz length, answer multiple-choice questions, and review your score and incorrect answers. The repository contains the app under `test-app/`.

## Features

- **Three topics**: JavaScript Basics, Node.js Fundamentals, and General Programming are defined in `test-app/data/questions.json`.
- **Selectable quiz length**: Choose all five questions, three questions, or five questions. The shorter choices are available when the selected category has enough questions.
- **Shuffled questions**: Questions are shuffled for each quiz using a Fisher–Yates shuffle.
- **Progress display**: View a progress bar and question count while playing.
- **Answer feedback**: See whether an answer is correct, the correct option when it is not, and an explanation when the question provides one.
- **Results and review**: See your score, percentage, performance message, and a review of incorrect answers.
- **Replay**: Choose whether to play another round without restarting the process.
- **Terminal styling**: Messages use ANSI escape codes; no color library is required.

## Tech Stack

- JavaScript using ES modules
- Node.js 18.0.0 or later (`engines` in `test-app/package.json`)
- Node.js built-ins: `node:fs/promises`, `node:url`, `node:path`, and `node:readline`
- No third-party runtime dependencies are declared.

## Getting Started

### Prerequisites

- Node.js 18.0.0 or later.
- A terminal that supports interactive standard input/output. ANSI color styling may depend on terminal support.

### Installation

Clone the repository, then change into the app directory:

```bash
git clone <repository-url>
cd Study/test-app
```

Replace `<repository-url>` with the repository's clone URL. The Node.js package manifest declares no dependencies, so installing packages is not required.

### Running the App

Start the interactive game from `test-app/`:

```bash
npm start
```

The script runs `node index.js`. You can also start the entry point directly:

```bash
node index.js
```

The application reads `data/questions.json` relative to `index.js`. It does not define a network service or listening port.

## Usage

1. Start the game with `npm start` from `test-app/`.
2. Choose a category by entering its displayed number: JavaScript Basics, Node.js Fundamentals, or General Programming.
3. Choose the quiz length. Each category currently contains five questions, so all three length choices are available.
4. Press Enter when prompted, then enter the number of your selected answer for each question. Invalid menu selections are rejected and prompted again.
5. Review your score and any incorrect answers, then answer `y` or `n` when asked whether you want to play again. Any response beginning with `y` (case-insensitive) starts another round.

The available question text, options, correct-answer indexes, and explanations are stored in `test-app/data/questions.json`. The answer indexes in that file are zero-based (the first option is `0`); the interactive menu displays options starting at `1`.

## Project Structure

```text
Study/
├── README.md                       # Project and app usage documentation
└── test-app/
    ├── index.js                    # Loads data and manages the interactive game loop
    ├── package.json                # Package metadata, scripts, and Node.js requirement
    ├── data/
    │   └── questions.json          # Categories, questions, options, answers, explanations
    └── src/
        ├── colors.js               # ANSI color and text-style helpers
        ├── input.js                # Readline prompts, selection, confirmation, and Enter pause
        └── quiz.js                 # Question shuffling, quiz state, scoring, and result display
```

## Available Scripts

Run these commands from `test-app/`:

| Command | Description |
| --- | --- |
| `npm start` | Starts the game with `node index.js`. |
| `npm test` | Runs Node's built-in test runner with `node --test`. No test files are present in this repository snapshot. |

## Testing

Run the package's test script from `test-app/`:

```bash
npm test
```

The script invokes Node's built-in test runner. No test files or separate lint, coverage, or build configuration are included in the repository snapshot, so no test cases or additional checks are documented here.

## License

`test-app/package.json` declares the package license as MIT. No separate `LICENSE` file is present in the repository snapshot.
