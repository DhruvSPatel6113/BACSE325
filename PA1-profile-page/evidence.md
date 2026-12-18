# Practice Lab 1 Evidence — Student Profile Page

* **Student:** Dhruv Patel
* **Course:** BACSE325 — Full Stack Web Development (Experiment 1)
* **GitHub Repository:** [https://github.com/DhruvSPatel6113/BACSE325](https://github.com/DhruvSPatel6113/BACSE325)
* **Source Code Folder:** [PA1-profile-page on GitHub](https://github.com/DhruvSPatel6113/BACSE325/tree/main/PA1-profile-page)

---

## Test Results

| Test | Expected result | Observed result | Pass / Fix |
| :--- | :--- | :--- | :--- |
| Submit an empty form | Submission blocked | Browser blocked submission and prompted to fill the required Name field | Pass |
| Use email `a@` | Email format rejected | Browser rejected `a@` with a native email validation prompt | Pass |
| Select neither reason | Submission blocked | Browser blocked submission and prompted to select one of the required radio options | Pass |
| Type message `Hello` | Message rejected as too short | Initially passed when message used `<input type="text">` without `minlength`; after switching to `<textarea minlength="10">`, browser rejected `Hello` as shorter than 10 characters | Fixed & Pass |
| Fill valid fields; select one reason; leave topics unchecked | Local demo success; no navigation or actual delivery | Displayed `Form checks passed. Demo only: no message was sent.` in `#feedback` without reloading or navigating | Pass |
| Select both topic checkboxes | Both remain selected | Both `HTML` and `Design` stayed checked independently | Pass |
| Select `Project`, then `Question` | Only `Question` remains selected | Selecting `Question` automatically deselected `Project` | Pass |
| Click labels; operate controls using `Tab`, arrows, and `Space` | Labels activate controls; all controls usable by keyboard | Clicking labels focused/toggled each control; `Tab`, arrow keys (on radios), and `Space` operated all inputs | Pass |
| Run rapid and repeated checks (Checkpoint 6) | Feedback stays visible until advanced; no result skipped | Clicking checks quickly kept the first result visible, incremented `Waiting:`, showed results in FIFO order including repeats, and ended with `All feedback read.` | Pass |
| Extract a copy of the final ZIP; open `index.html` | Images and feedback work using only the submitted files | Pending final ZIP packaging — run after compressing `profile-page/` into `<register-number>-experiment-1.zip` | Pending ZIP check |

---

## Fault Found, Cause, and Fix

* **Fault:** The `Check form structure` button failed, typing a 5-character message (`Hello`) was accepted instead of rejected, and clicking the `Message:` label did not focus the message input.
* **Cause:** The message field was written as `<input type="text" name="msg" required>` instead of `<textarea>`, had no `minlength="10"` attribute, and had no `id="msg"` matching `<label for="msg">`. Additionally, the form used `id="contact_form"` instead of `id="contact-form"`.
* **Fix:** Replaced the message input with `<textarea id="msg" name="msg" rows="4" required minlength="10"></textarea>` and updated the form ID (and CSS selectors) to `contact-form` to match the unmodified `feedback.js`.

---

## Explanations

1. **Why these three list types? (And why goals are ordered while hobbies are not):**
   * `<ul>` (unordered list) is used for hobbies because hobbies have no required sequence.
   * `<ol>` (ordered list) is used for learning goals because they follow the intended step-by-step order (Cybersecurity, then Robotics and Automation, then building a startup).
   * `<dl>` (description list with `<dt>` and `<dd>`) is used for technical terms because each term is paired directly with its definition.
2. **Why do radio buttons share a `name`?**
   * Sharing `name="reason"` groups the radio inputs into one mutually exclusive choice so selecting one deselects the others and submits only one value for `reason`.
3. **How do `alt` and `figcaption` differ?**
   * `alt` is an attribute on `<img>` that substitutes for the image when it cannot load or when read by a screen reader. `<figcaption>` is visible text inside `<figure>` that provides context or a caption alongside the displayed image.
4. **Why is client-side validation insufficient for a real service?**
   * Browser validation runs on the user's machine and can be bypassed easily via DevTools, disabling HTML constraints, or sending raw HTTP requests directly to the server. A real service must validate and sanitize all inputs on the backend.
5. **Why would writing each new result directly into `#feedback` lose unread feedback?**
   * Overwriting `panel.textContent` immediately replaces the previous message before the user has read it. Queuing results in an array (`waiting.push` / `waiting.shift`) preserves unread messages in FIFO order until `Next feedback` is clicked.

---

## Code Assistance & Reused Material

* **Starter template & queue script (`feedback.js`, `#aside` markup):** Provided by the BACSE325 course instructor.
* **Typography:** Google Fonts (`Inter`).
* **Project gallery visuals (`images/spd/*.png`, `images/apex-scada/output.png`):** Author's own project screenshots/dataset images.
* **Profile avatar (`images/profile.jpg`):** Generated using AI image generation and edited to match the dark theme.
* **HTML/CSS audit, restructuring, and documentation drafting:** Assisted by an AI coding assistant.
