# FunTypr

FunTypr is a browser-based typing speed test. It measures words per minute (WPM) and accuracy in real time over configurable time limits. It is implemented in HTML, CSS and vanilla JavaScript, with no frameworks, build tools or backend.

## Overview

The user selects a test duration and begins typing. The timer starts on the first keystroke. Each character is evaluated against the target text as it is typed, and live statistics are updated every second. When the timer expires, a summary of the session is displayed.

## Features

- Selectable test durations: 15, 30, 60 and 120 seconds
- Live display of remaining time, WPM and accuracy
- Per-character feedback with a distinct state for correct, incorrect and pending characters
- Randomly generated text (80 words per session) drawn from a built-in word list
- Backspace handling within a word and across word boundaries
- End-of-test summary: WPM, accuracy, characters typed, errors and elapsed time
- Keyboard restart with the `Tab` key
- Responsive layout for desktop and mobile screens

## Getting Started

### Prerequisites

A modern web browser. No installation or dependencies are required.

### Run Locally

```bash
git clone https://github.com/abhinay377/FunTypr.git
cd FunTypr
```

Open `index.html` in a browser. Alternatively, serve the directory with a local web server:

```bash
python -m http.server 8000
```

The application is then available at `http://localhost:8000`.

## Usage

1. Select a test duration.
2. Click the text area to focus it.
3. Begin typing. The timer starts automatically on the first keystroke.
4. Press `Space` to advance to the next word and `Backspace` to correct errors.
5. Review the results when the timer ends.
6. Press `Tab` or select **Restart** to begin a new test.

### Keyboard Controls

| Key | Action |
| --- | --- |
| `Tab` | Restart the test with newly generated text |
| `Space` | Advance to the next word |
| `Backspace` | Delete the previous character |

## Scoring

| Metric | Calculation |
| --- | --- |
| WPM | (correct characters / 5) / elapsed minutes |
| Accuracy | (correct characters / total characters typed) x 100 |
| Errors | Count of incorrectly typed characters |

A word is defined as five characters, consistent with standard typing test conventions.

## Project Structure

```
FunTypr/
├── index.html     Page markup and application logic
├── project.css    Styling, theme, animations and responsive rules
└── img.png        Application logo
```

## Technology Stack

- HTML5
- CSS3 (custom properties, flexbox, grid, backdrop filter, keyframe animations)
- JavaScript (ES6, no libraries)
- Google Fonts: Outfit and JetBrains Mono

## Roadmap

- Persist personal best scores using `localStorage`
- Add punctuation and numbers modes
- Support additional word lists and difficulty levels
- Display a WPM-over-time chart after each test
- Add a light theme

## Contributing

Contributions are welcome. To propose a change:

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Describe your change"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a pull request.

## Author

Bitla Abhinay

- GitHub: [abhinay377](https://github.com/abhinay377)
- LinkedIn: [Abhinay-Bitla](https://www.linkedin.com/in/Abhinay-Bitla)
