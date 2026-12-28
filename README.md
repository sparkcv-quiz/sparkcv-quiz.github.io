# SparkCV workshop quiz

Three short quizzes, one before each part of the workshop. The trainer page shows which cases to explain, based on the answers.

- Quiz: https://sparkcv-quiz.github.io/
- Trainer page (needs the PIN): https://sparkcv-quiz.github.io/#trainer

**This page is public.** Never put the PIN, questions with answers, or annotator names and scores here. Questions are changed on the trainer page, not on GitHub.

## Change the questions

1. Open the trainer page and enter the PIN.
2. Choose the group at the top: Mexico, or Hyderabad + Bangalore. Each group has its own questions.
3. At the bottom of the page, open **Change the questions** and click **Download current questions**. You can also use the Question inventory tab in the trainer kit.
4. Change the rows in Google Sheets. Keep the first row as it is.
5. Save it with **File > Download > Comma-separated values (.csv)**.
6. Choose the file on the trainer page. It is checked first, and any problem is shown with its row number.
7. Read the list of questions and right answers, then click **Replace questions**.

Repeat steps 2 to 7 for the other group if it needs the same questions.

### How the inventory file should look

One row is one question. Each quiz needs exactly 6 questions, numbered 1 to 6. You can upload one quiz or all three. A quiz that is not in the file stays as it is.

| Column | What to write | Must be filled |
|---|---|---|
| Quiz | 1, 2 or 3 | Yes |
| Question no. | 1 to 6, or `Extra` for an extra case with no question | Yes |
| Quiz title | Name of the quiz, for example Find it on the right site | In at least one row of the quiz |
| Topic | A few words. The trainer page shows it in What to teach now | Yes |
| Question | The question people see | Yes |
| Option A to Option D | 4 different answers | Yes |
| Right answer | Only the letter: A, B, C or D | Yes |
| Why | One line shown to people after the quiz closes | Yes |
| Case | Case number, for example 1A. This links the question to its case | No |
| Say this | What the trainer says | Only in Extra rows |
| What went wrong | The mistake in the real task | No |
| Case answer | The right answer for the case | No |
| Assigned site | For example Falabella | No |
| Reference page | Full link, starting with https:// | No |
| Competitor page | Full link, starting with https:// | No |

Example (made up):

| Quiz | Question no. | Quiz title | Topic | Question | Option A | Option B | Option C | Option D | Right answer | Why | Case |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | Find it on the right site | Read the size | The mug is 300 ml. The site has only 500 ml. What do you answer? | Exact Match | No Match, Variant Available | No Match, Item Not Available | Not Sure | B | Volume counts as size, and size is a variant. | 1A |

An Extra row needs Quiz, Question no. (`Extra`), Topic and Say this. Leave the question, options and right answer empty.

### How questions and cases are linked

The case details in a row belong to the question in the same row. If fewer than 70% get that question right, the trainer page lists its case under **What to teach now**, with the talking points and links.

### Before you replace questions

- Close the quiz first. Questions cannot be replaced while a quiz is open for that group.
- If people have already answered, click **Download all answers** first. Replacing clears their scores from the page.
- Put the right answers on different letters, so people cannot guess a pattern.

## Change the page text, colours or layout

1. Open [index.html](index.html) and click the pencil icon.
2. Press Ctrl+F, find the text, and change only the words between the quote marks.
3. Click **Commit changes...**, keep **Commit directly to the main branch**, and click **Commit changes**.
4. Wait about a minute, then refresh the quiz and the trainer page and check that both open.

Do not change the line that starts with `const URL_`, or the column names in `COLS`. Do not publish a change while a quiz is running.

## If something breaks

1. Open [the list of changes](https://github.com/sparkcv-quiz/sparkcv-quiz.github.io/commits/main/index.html) and open the last version of index.html that worked.
2. Copy all of its text, edit index.html, replace everything with it, and commit.

Saved answers and questions are not affected by a page change.
