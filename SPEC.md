# Pennsylvania Learner's Permit Practice Test
## Application Specification

Version: 1.0

## 1. Project Overview

Develop a lightweight, browser-based application that allows users to practice for the Pennsylvania learner's permit knowledge test.

The application will present randomized multiple-choice tests drawn from a larger question bank. Users will complete a test, receive a score, review their answers, and choose whether to repeat the same test or generate a new test.

The application must be simple to use, especially on mobile devices.

## 2. Goals

The application must:

1. Help users study Pennsylvania driving laws and safe driving practices.
2. Provide practice tests that follow the official PennDOT question count and passing score.
3. Maintain a question bank larger than a single test.
4. Randomly select questions for each new test.
5. Allow users to retake the same test.
6. Allow users to retake a test with new questions.
7. Provide meaningful feedback and explanations.
8. Run as a static website without requiring a backend or user account.

## 3. Official Practice Test Format

Each practice test must use the following format:

| Requirement | Value |
|---|---|
| Questions per test | 18 |
| Answer choices per question | 4 |
| Correct answers required | 15 |
| Passing score | 15 out of 18 |
| Passing percentage | Approximately 83.3% |

The application must clearly identify the test as an unofficial practice test.

The question bank must contain more than 18 questions.

## 4. User Interface

### 4.1 Start Screen

The start screen must display:

- Application title.
- Brief description.
- Number of questions per test.
- Passing score.
- Start New Test button.
- Optional instructions explaining how the test works.

The start screen should clearly state that the application is a practice tool and not an official PennDOT test.

### 4.2 Test Screen

The test screen must display:

- Current question number.
- Total number of questions.
- Progress indicator.
- Question text.
- Four answer choices.
- Previous Question button.
- Next Question button.
- Submit Test button when appropriate.

The interface must clearly indicate which answer is currently selected.

Users must be able to change their answer before submitting the test.

### 4.3 Mobile Answer Controls

The application must be usable on smartphones without requiring the user to type answers.

Answer choices must be large enough to tap comfortably.

The application should support:

- Touch input.
- Mouse input.
- Keyboard navigation where practical.

The page must not require horizontal scrolling on typical mobile screens.

### 4.4 Results Screen

After submitting the test, display:

- Number of correct answers.
- Number of incorrect answers.
- Final percentage.
- Pass or fail status.
- Required passing score.
- Review Answers button.
- Retake Same Test button.
- New Test button.

Example:

```text
Practice Test Results

Correct: 16
Incorrect: 2
Score: 88.9%

PASSED

Passing score: 15 out of 18

[Review Answers]
[Retake Same Test]
[New Test]
```

## 5. Question Bank

### 5.1 Question Requirements

Every question must contain:

- Unique question ID.
- Question text.
- Four answer choices.
- Correct answer index.
- Explanation.
- Category.
- Optional source reference.

Example question:

```javascript
{
  id: "traffic-sign-001",
  category: "Traffic Signs",
  question: "What does a red octagonal sign mean?",
  answers: [
    "Yield",
    "Stop",
    "Do not enter",
    "Railroad crossing"
  ],
  correct: 1,
  explanation: "A red octagonal sign indicates that the driver must stop."
}
```

The correct answer index uses zero-based indexing.

For example, index 0 represents the first answer and index 3 represents the fourth answer.

### 5.2 Question Categories

The question bank should include questions covering:

- Traffic signs and signals.
- Right-of-way.
- Speed limits.
- Intersections.
- Turning and lane usage.
- Parking.
- Highway driving.
- Sharing the road.
- Pedestrians and bicycles.
- School buses.
- Railroad crossings.
- Alcohol and impaired driving.
- Weather and road conditions.
- Vehicle safety.
- Emergency situations.
- Pennsylvania-specific driving laws.

### 5.3 Question Bank Size

The initial release should contain at least 60 questions.

The question bank should be designed so that additional questions can be added without modifying the test logic.

The application should not require a fixed question count in the question-bank data.

### 5.4 Question Validation

The application must validate the question bank before starting a test.

A valid question must have:

- A unique ID.
- Non-empty question text.
- Exactly four answer choices.
- Four non-empty answer choices.
- A correct answer index between 0 and 3.
- A non-empty explanation.

If invalid questions are found, the application should exclude them from testing and report the problem during development.

The application must not start a test if fewer than 18 valid questions are available.

## 6. Test Generation

### 6.1 New Test

When the user selects New Test:

1. Retrieve all valid questions.
2. Randomly shuffle the question bank.
3. Select 18 questions.
4. Store the selected questions as the current test.
5. Initialize the user's answers.
6. Display the first question.

The same question must not appear more than once in a single test.

### 6.2 Randomization

Use a proper array-shuffling algorithm, such as Fisher-Yates.

The application should randomize:

- Question selection.
- Question order.

Randomizing answer-choice order is optional. If implemented, the correct answer index must be updated accordingly.

### 6.3 Avoiding Repeated Questions

The application should attempt to provide a different set of questions when the user starts a new test.

If enough questions are available, the new test should not reuse questions from the immediately preceding test.

If the question bank is too small to avoid reuse, the application may reuse questions while still selecting 18 unique questions for the current test.

## 7. Answer Selection

Users must be able to select one answer for each question.

The application must:

- Store the selected answer.
- Display the selected state.
- Allow the answer to be changed before submission.
- Preserve answers when navigating between questions.

Users should be able to navigate backward and forward through the test.

The application should indicate which questions have not yet been answered.

## 8. Test Submission and Scoring

### 8.1 Submission

When the user submits the test:

1. Verify that all questions have been answered.
2. If questions are unanswered, display a confirmation or warning.
3. Calculate the final score.
4. Determine whether the user passed.
5. Display the results screen.

The application should allow users to submit a test with unanswered questions if they explicitly confirm. Unanswered questions count as incorrect.

### 8.2 Scoring

Each correct answer is worth one point.

Incorrect or unanswered questions receive zero points.

The final score is:

```text
Correct Answers / 18
```

The percentage is:

```text
Correct Answers / 18 * 100
```

The user passes when:

```text
Correct Answers >= 15
```

### 8.3 Feedback

After submission, the application must identify:

- The user's selected answer.
- The correct answer.
- Whether the answer was correct.
- The explanation.

The application may show feedback immediately after submission or in a separate review screen.

For the initial version, feedback should be shown after the entire test is submitted rather than revealing the correct answer during the test.

## 9. Retake Options

### 9.1 Retake Same Test

When the user selects Retake Same Test:

- Reuse the same 18 questions.
- Preserve the question order.
- Reset all selected answers.
- Reset the score.
- Start at question 1.

The retake must not reuse the previous answers.

### 9.2 New Test

When the user selects New Test:

- Generate a new randomized test.
- Select 18 questions from the question bank.
- Reset all answers and scoring.
- Start at question 1.

The application should attempt to avoid repeating questions from the immediately preceding test.

## 10. Answer Review

The review screen must display all 18 questions.

For each question, show:

- Question text.
- User's answer.
- Correct answer.
- Correct or incorrect status.
- Explanation.

The review screen should make incorrect answers easy to identify.

Users should be able to return to the results screen or start another test.

## 11. State Management

The application should maintain the following state:

```javascript
{
  currentTest: [],
  currentQuestionIndex: 0,
  selectedAnswers: {},
  testSubmitted: false,
  score: 0,
  previousTest: []
}
```

The implementation may use a different state structure if it provides the same behavior.

### 11.1 Persistence

The initial version does not require user accounts or server-side persistence.

Optional local storage may be used to save:

- Best score.
- Number of tests completed.
- Number of tests passed.
- Most recent score.

The application must continue to work if local storage is unavailable.

## 12. Technical Requirements

The application should use:

- HTML5.
- CSS3.
- JavaScript.

The application must:

- Run in current desktop and mobile browsers.
- Work as a static website.
- Require no server-side processing.
- Require no external API.
- Require no account or login.
- Be suitable for hosting on GitHub Pages.

The initial version should not require a JavaScript framework.

## 13. Accessibility and Usability

The application should:

- Use readable text sizes.
- Provide sufficient color contrast.
- Use semantic HTML controls.
- Support keyboard navigation.
- Provide visible focus indicators.
- Avoid relying on color alone to indicate correctness.
- Use accessible labels for answer choices and buttons.
- Keep controls large enough for touch interaction.

## 14. Error Handling

The application must handle:

- Fewer than 18 valid questions.
- Invalid question data.
- Missing answer selections.
- Invalid stored state.
- Browser storage being unavailable.

Errors should be displayed in a clear and understandable way.

The application must not crash because of a single malformed question.

## 15. Testing Requirements

The implementation should be tested to verify:

### Question Bank

- Questions have unique IDs.
- Every question has four answers.
- Correct answer indexes are valid.
- Explanations are present.
- At least 18 valid questions exist.

### Test Generation

- Exactly 18 questions are selected.
- No question appears twice in a test.
- New tests are randomized.
- New tests attempt to avoid the immediately preceding test.

### Answer Selection

- Answers can be selected.
- Answers can be changed.
- Answers remain selected when navigating.
- Unanswered questions are identified.

### Scoring

- Correct answers receive one point.
- Incorrect answers receive zero points.
- Unanswered answers receive zero points.
- 15 correct answers results in a pass.
- 14 correct answers results in a fail.
- The percentage is calculated correctly.

### Retakes

- Retaking the same test uses the same questions and order.
- Retaking the same test clears previous answers.
- Starting a new test generates a new selection.
- Both retake options work after passing and failing.

### User Interface

- The application works on mobile devices.
- Buttons are usable with touch.
- The test can be completed without a physical keyboard.
- The results screen displays the correct score.
- The review screen displays correct answers and explanations.

## 16. Acceptance Criteria

The application is complete when:

1. The start screen displays the test format.
2. The question bank contains at least 60 valid questions.
3. A new test selects exactly 18 questions.
4. Each question has four answer choices.
5. The user can select and change answers.
6. The user can navigate through the test.
7. The application calculates the score correctly.
8. A score of 15/18 or higher is a pass.
9. The results screen displays the score and status.
10. The user can review all answers.
11. The user can retake the same test.
12. The user can generate a new test.
13. The application works on mobile devices.
14. The application runs without a backend.
15. The application can be hosted on GitHub Pages.
16. The application clearly states that it is an unofficial practice tool.

## 17. Future Enhancements

Potential future features include:

- More questions and additional categories.
- Category-specific practice tests.
- Traffic-sign image questions.
- Question difficulty levels.
- Study mode with immediate feedback.
- Timed practice tests.
- Progress tracking.
- A missed-question practice mode.
- Exportable test results.
- Improved randomization that balances question categories.

These features are not required for the initial release.
