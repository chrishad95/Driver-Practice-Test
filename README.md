# Pennsylvania Learner's Permit Practice Test

A simple, mobile-friendly web application to help people study for the Pennsylvania learner's permit knowledge test.

The application provides randomized practice tests using a larger bank of questions covering Pennsylvania traffic laws, road signs, safe driving practices, and general driving knowledge.

## Features

- **PennDOT-style practice test:** 18 multiple-choice questions per test.
- **Practice passing score:** 15 correct answers out of 18.
- **Question bank:** A collection of questions larger than a single test.
- **Randomized tests:** Each new test selects a different combination of questions when possible.
- **Retake the same test:** Repeat the previous test using the same questions.
- **Retake with new questions:** Generate another test from the question bank.
- **Answer feedback:** Review correct answers and explanations.
- **Final score:** See the number of correct and incorrect answers and whether the practice test was passed.
- **Mobile-friendly interface:** Designed to work on phones, tablets, and desktop browsers.
- **No account required:** The application can be used without registration or login.
- **No backend required:** The application runs entirely in the browser.

## Getting Started

### Run locally

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/pa-permit-practice.git
   ```

2. Open the repository directory.

3. Open `index.html` in a modern web browser.

No build process or package installation is required for the standalone version.

### GitHub Pages

The application can be hosted using GitHub Pages.

1. Open the repository on GitHub.
2. Select **Settings**.
3. Select **Pages**.
4. Choose the main branch and the repository root directory.
5. Save the settings.

After GitHub Pages finishes publishing, the application will be available at the generated website address.

## Project Structure

```text
pa-permit-practice/
├── index.html
├── README.md
├── SPECIFICATION.md
└── assets/
    ├── css/
    │   └── styles.css
    ├── js/
    │   ├── app.js
    │   ├── questions.js
    │   └── test.js
    └── images/
        └── signs/
```

The project may also be implemented as a single HTML file containing its CSS and JavaScript. The structure above is a suggested organization for a maintainable version.

## Question Content

Questions should be based on the current Pennsylvania Driver's Manual and other authoritative PennDOT materials.

Each question should include:

- A unique identifier.
- The question text.
- Four answer choices.
- The correct answer.
- An explanation.
- A topic or category.
- A source reference when applicable.

The question bank should contain substantially more than 18 questions so that users can practice repeatedly.

## Official Test Information

The Pennsylvania learner's permit knowledge test uses:

- 18 multiple-choice questions.
- 15 correct answers required to pass.

This application follows that format for practice purposes. It is an unofficial study tool and is not affiliated with or endorsed by PennDOT.

Always consult the current [Pennsylvania Driver's Manual](https://www.pa.gov/agencies/dmv/driver-services/pennsylvania-drivers-manual.html) when studying for the actual permit test.

## Technology

The application is intended to use:

- HTML5
- CSS3
- JavaScript
- Browser local storage, if needed for optional progress tracking

No external database, server, or API is required.

## License

Choose a license for this repository before distributing the project. The MIT License is a common option for open-source projects.

## Disclaimer

This application is intended for educational and practice purposes only. Questions and explanations should be reviewed against current Pennsylvania driving laws and PennDOT publications. Completing a practice test does not guarantee passing the official knowledge test.
