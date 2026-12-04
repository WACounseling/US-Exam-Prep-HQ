# Exam Prep HQ: Upper School

A free study-planning website for Woodward Academy Upper School students (grades 9–12) preparing for semester exams. Students upload their own study guides, and the site turns them, plus their grades, confidence, and schedule, into short daily study sessions. It works on laptops and iPads.

It's a plain website (HTML, CSS, and JavaScript). There's no server and no database. Students' information stays in their own browser and, if they sign in, their own Google Drive.

This is a separate copy of the Middle School site. It works the same way, with these differences:

| | Middle School | Upper School |
|---|---|---|
| Grades | 7–8 | 9–12 |
| Classes | Class levels (like "English 8 HP") with preloaded study guides | General classes: English, Science, Social Studies, Math, World Language, plus up to 2 **Other** classes the student names |
| Study guides | Loaded by staff on the manager page | Each student uploads their own (PDF, Word, photo, or pasted text) |
| Classes not taken | n/a | Students uncheck **I have this exam** for any class they don't take |
| Tutorials | 3:15–3:40 p.m. | Two times: **morning 10:40–11:10 a.m.** and **afternoon 3:15–3:40 p.m.** On exam days: **Exam Tutorial 1 (11:15 a.m.–12:30 p.m.)** and **Exam Tutorial 2 (1:30–2:45 p.m.)** |
| Exams | 70 minutes | **2 hours** (8:45–10:45 a.m.), including **Computer Science** and **conflict exams on Fri., Dec. 18** |
| MindPrint | Yes | No |

## What students do

- **Setup (about 5 minutes):** five short screens.
  1. Name and grade
  2. For each class: **I have this exam** (on or off; Computer Science starts off), letter grade, and a 😵 to 😎 face. **+ Add another class** adds up to 2 Other classes, each with its own name and exam date (for example, "AP Psychology" on Dec. 10).
  3. What's already on their calendar (practices, rehearsals, jobs), with quick day buttons like **Mon & Wed** or **Every weekday**
  4. When they like to study
  5. Extended time (optional)
- **My classes:** upload each class's study guide. The reader finds the topics, and students rate each one. They can also turn classes on or off, add an Other class, or change an Other class's name or exam date.
  - Topics are grouped the way the study sessions cover them, so a big topic shows its parts ("Session 1," "Session 2"). Each part shows **✓ Reviewed** once a study session covering it is done, and stays on the list. Each topic shows "2 of 4 study sessions done," and each class shows "6 of 15 study sessions done."
  - Once a study guide is uploaded, the upload box is hidden. Removing the file (✕) brings it back.
  - **"My questions" links** (on tutorials, after "Stuck?", and on Today's tutorial reminders) open that class and jump to its **My questions for my teacher** box.
- **Today:** that day's sessions. Tap **▶ Start** for a timer, numbered steps, and a check-in ("How does this topic feel now?") that adjusts the plan.
  - The session opens with **"Let's get ready for this session"** (day, time, and materials). **The timer doesn't start on its own:** it pulses and says "Ready to study? Tap the timer to start." Tapping it pauses and restarts it.
  - **Closing a session pauses it.** The session shows **⏸ In progress** and a **▶ Resume** button, even after the page is reloaded. Also: **Add a session today**, **Feeling overwhelmed?**, and one-tap tutorial suggestions.
- **My Study Plan:** every session, starting with the next 7 days. Tap any session for details, **Start**, **Move it**, or **Mark done**. Missed sessions can be done now, moved, or **fit into the next session** for that class.
- **My Weekly Schedule:** a 7-day calendar starting today. **+ Add** on any day adds a tutorial (morning or afternoon; exam tutorials on exam days), something they're busy with, or a day off.
  - **Drag and drop:** drag a study session to another day (on an iPad, press and hold first). It keeps its time if open, or moves to the closest open time in the student's study hours. It can't go on a past day, a day off, or on or after that class's exam. Study group sessions don't move. Moved sessions stay put when the plan updates, and **Undo** is offered.
  - **Activity times:** a start time, then either an end time or **How long**. End times only list times later the same day.
- **Extended time:** students who aren't sure what they get are told to ask that subject's teacher, who has a copy of their accommodations form.
- **Plan-ready page** (after setup): **Print**, **Share**, **View on my dashboard**, and add to a calendar.
- **Tips open as pop-ups** over the page the student is on.
- **Print my plan** (choose **Just my schedule** or **My full plan**), **Add to my calendar** (Google, or the iPad's Calendar app), **Print my exam week page**, **Share with a parent or advisor**, and a **backup file** to move a plan to another device.
- **Built for high school:**
  - **Exam-day afternoons:** students are done by 2:45 p.m. on exam days, so the plan can schedule study for the *next* exam starting at 3 p.m. (on by default; a checkbox in My Weekly Schedule > My study times).
  - **Exam review days** (Dec. 9 and 10) show on the calendar and My Study Plan. Today reminds students the night before to bring their questions and study guides.
  - **Exam format:** on My classes, students can mark each exam as mostly multiple choice, essays, problems, or a mix. Practice exams match it: timed essay outlines, timed multiple-choice sets, or mixed problem sets.
  - **Sessions per day:** school days default to 2 (students can pick 1, 2, or 3). Weekend days default to 3 (students can pick 2, 3, or 4 under My study times > More options; with 50- or 60-minute sessions, a note says how long 4 sessions takes). "Add more study time" also offers **Up to 4 sessions on weekend days** when a plan is tight.
  - **Longer sessions** (50 or 60 minutes) and an optional **full-length practice exam** (the real exam length, including extended time) on a weekend before the student's shakiest class.
  - **Mistake log:** after a session, or on My classes, students write down what they got wrong. Their next session for that class starts by redoing it, and practice exams start with the whole log. "✓ Got it now" clears an item.
  - **Study groups:** "Add a study group" on My Weekly Schedule (class, topic, friends, and time). It counts as a session for that topic, and the plan works around it.
  - **Busy-time buttons** for Work shift, Club, Driving / commute, and Varsity game, plus **Every other week** for rotating shifts.
  - **Exam week smarts** tips: all-nighters, energy drinks, cumulative exams, two exams in one day, and phones.
- **Short on time mode:** when an exam is close or topics don't all fit, the plan combines smaller topics into focus reviews and shows one calm note with **Add more study time**.
- **Help** (top of every page), **Aa** text and display settings, read-aloud, and **Start over**.
- **Demo mode:** add `?demo` to the site address to show a made-up 10th grader, Jordan, on a projector. Nothing is saved to anyone's account.

## 1. Put the site on GitHub Pages (about 10 minutes)

1. Sign in at [github.com](https://github.com).
2. Click **+** (top right), then **New repository**. Name it something like `Exam-Prep-HQ-Upper`, set it to **Public**, and click **Create repository**.
3. On the new repository page, click **uploading an existing file**.
4. Unzip `exam-prep-hq-upper.zip`. Open the `exam-prep-hq-upper` folder, select **everything inside it** (`index.html`, `css`, `js`, `assets`, `README.md`, `.nojekyll`), and drag it onto the upload page. Click **Commit changes**.
   - On a Mac, press `Cmd + Shift + .` in Finder to see the hidden `.nojekyll` file.
5. Go to **Settings > Pages**. Set **Source** to *Deploy from a branch*, choose **main** and **/ (root)**, and click **Save**.
6. After a minute or two, your link appears at the top of that page, like `https://YOUR-USERNAME.github.io/Exam-Prep-HQ-Upper/`.

**Keep this separate from the Middle School repository.** Don't upload these files into the Middle School repo, or the other way around.

## 2. Turn on Google sign-in (optional)

If you already set up Google sign-in for the Middle School site **under the same GitHub account**, you can reuse the same Client ID. Both sites share the same web address (`https://YOUR-USERNAME.github.io`), which is what Google checks. Paste the same ID into `js/config.js` here.

If you haven't set it up yet, follow the Google sign-in steps in the Middle School README (create a Google Cloud project, enable the Drive and Calendar APIs, set the consent screen to **Internal**, create a Web application Client ID with `https://YOUR-USERNAME.github.io` as the authorized origin, and ask IT to trust the app for students under 18). Then paste the Client ID into `GOOGLE_CLIENT_ID` in `js/config.js`.

Students who sign in get a Drive folder named **Exam Prep (Upper School) - Fall 2026**, separate from any Middle School folder.

## 3. Settings you can change (`js/config.js`)

- `EXAMS`: the main classes, with exam dates (`YYYY-MM-DD`), colors, and icons. Currently: English Dec. 11, Science Dec. 14, Social Studies Dec. 15, Math Dec. 16, World Language Dec. 17, and Computer Science Dec. 18. Computer Science has `defaultOff: true`, so it starts unchecked in setup.
- `CONFLICT_DATE`: the conflict exam day (Dec. 18). On My classes, each class has **My exam is on the conflict day**, which moves that exam to this date.
- `EXAM_TUTORIALS`: the exam days with tutorials after the exam (Dec. 11 and Dec. 14–17) and their times. On those days, adding a tutorial offers Exam Tutorial 1 or 2 instead of the regular times, and the exam-morning screen on Today shows them with an **Add an exam tutorial** button. Dec. 18 has no tutorials (noon dismissal).
- `OTHER_SLOTS`: how many Other classes a student can add (currently 2). `OTHER_STYLES` sets their colors and icons.
- `EXAM_MINUTES`: standard exam length (currently 120, from the daily planner's 8:45–10:45 exam block). Extended time is figured from this: time and a half is 180 minutes, double time 240.
- `TUTORIAL_TIMES`: the tutorial times students choose from (morning 10:40–11:10 a.m., afternoon 3:15–3:40 p.m.). `TUTORIAL_START` / `TUTORIAL_END` is the time used for one-tap tutorial suggestions.
- `GRADE_LEVELS`: the grades shown in setup (9–12).
- `EXAM_DAY_STUDY`: when exam-day afternoon study can start (3 p.m.).
- `REVIEW_DAYS`: in-class exam review days (Dec. 9 and 10).
- `SESSION_LENGTHS`: the session lengths students can choose (20 to 60 minutes).
- `GRADES`: the letter grade scale. Students only pick letters, and percentages are never shown.
- `DRIVE_FOLDER_NAME` and `SEMESTER_LABEL`: change each semester so students get a fresh Drive folder.
- `STORAGE_PREFIX`: the name for saved data in the browser. **Keep it different from the Middle School site** (it's `examPrepHQ.upper`). Both sites share one web address, so they'd otherwise share saved plans on the same device.
- `MINDPRINT`: `false` hides every MindPrint option.

Tips, the tutorial guide, myths, and other reading content are in `js/content.js`.

## 4. Privacy

- GitHub only hosts the website files. It never receives student information.
- Student entries stay in their browser and, if they sign in, in their own Google Drive. There's no database, analytics, or tracking.
- Study guides are read inside the browser. Their text is never sent anywhere.
- Fonts load from Google Fonts. The PDF and Word readers load from cdnjs.cloudflare.com.

## 5. How the study guide reader works

Students upload a PDF, Word file, or photo, or paste the text. The reader looks for, in order:

1. **A summary table** ("Topics | What's covered | How to study"). The "How to study" column becomes the materials named in each session.
2. **Lesson or section packets** ("Unit 1: …", "Lesson 2 – …", "Topic 3: …"). Each becomes a topic, with its packet pages.
3. **Headings** (larger or bold text), with short lines under them as details.

Students always see what was found and choose which topics to keep before anything is added. They can rename, remove, or add topics on My classes. Photos and scanned PDFs without real text can't be read; students paste the text or type topics instead.

## 6. How the plan is built

- Each topic gets 1 to 4 sessions based on confidence and grade, spaced at least 2 days apart, with a practice exam for each class the day before its exam where possible.
- Sessions are 30 minutes (students can choose 20–45) with breaks, inside the study times they picked, and around busy times and tutorials.
- **Short on time:** if an exam is 4 days away or less, or topics don't all fit, the plan skips the gear check, combines up to 3 topics into one focus review, and shows a calm note instead of warnings. Students can tap **Add more study time**.
- Classes a student doesn't take, and exams that are over, are left out of the plan.

## 7. Layout and accessibility

- Checked on laptop screens (1366×768 and 1440×900) and iPad sizes in portrait and landscape. My Weekly Schedule shows a 7-day grid on laptops and iPad landscape, and one row per day on iPad portrait. Phones get bottom tabs.
- Every page passes automated WCAG 2.1 AA checks (axe-core).
- Printing works inside the page, which iPad Safari handles reliably.
- Please do a final check on a real iPad and a real laptop before launch.

## 8. Testing on your own computer

In the `exam-prep-hq-upper` folder, run `python3 -m http.server 8000` and open `http://localhost:8000` (add `?demo` for the demo student).
