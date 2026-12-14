All-in-one student app: class timetable with attendance tracker and skip calculator, study planner with exam prep and focus timer, SGPA calculator, personal budget, expense splitter and habit tracker.

Built with plain HTML, CSS and JavaScript. It runs in any browser, needs no installation or server, and keeps your data on your own device.

Live demo: https://Bandi-Vijnatha.github.io/campus-hub/

Features

Today

• Greeting card with classes today, tasks pending and habits done
• Mark each class Present, Absent or Off (holiday or cancelled)
• Next tasks due and a quick habit check-in
• Weekly report: classes attended and missed, focus sessions, spending on needs and wants, and a bar chart of habits done per day
• Appearance switch: Auto, Light or Dark
• Backup and restore of all your data

Classes

• Add subjects with a target attendance percentage (default 75%)
• Attendance ring per subject, with a message such as "You can miss 3 more classes" or "Attend the next 2 classes to reach 75%"
• Weekly timetable (Monday to Saturday)
• Month calendar: green for attended, red for missed, grey for a class that was off

Study

• Exam countdowns
• Task list with subject and due date
• Exam prep tracker: list units or topics for each exam and see the percentage covered
• Focus timer: 25-minute sessions, counted per day
• SGPA calculator from credits and grade points (0 to 10)

Money

• Personal: set your monthly income, log entries as Need, Want, Saving or Investment, and compare them with a 50/30/20 plan
• Savings goals with progress bars
• Investment estimate: monthly amount, yearly return and number of years
• Split bills: add people, log who paid, split equally, see balances and who should pay whom

Habits

• Daily check-in, streak count and a 7-day strip for each habit

How attendance is calculated

• Attendance % = classes attended / classes held x 100
• "Off" classes are not counted as held
• If you are above your target, the app shows how many classes you can still miss: floor(attended x 100 / target - held)
• If you are below your target, it shows how many classes in a row you must attend: ceil((target x held - 100 x attended) / (100 - target))

Run it locally

1. Download index.html (the app file).
2. Double-click it to open it in your browser.

That's all. There is nothing to install and no build step.

Deploy on GitHub Pages

1. Create a public repository and upload index.html and this README.md.
2. Go to Settings > Pages.
3. Under Branch, choose main and the / (root) folder, then save.
4. After a minute or two your site is live at https://Bandi-Vijnatha.github.io/Campus-hub/.

Your data and privacy

• Everything is saved in your browser's local storage on the device you use. There is no account, server or database.
• The repository contains only code. It never holds anyone's personal entries.
• Data does not sync between devices. To move it, use Backup at the bottom of the Today tab: copy the text on one device and paste it into Restore from text on another.
• The backup includes your money entries, so keep it private.
• Clearing your browser data will erase the app's data, so take a backup first.

Built with

• HTML, CSS and vanilla JavaScript in a single file
• Browser local storage for saving data
• Google Fonts (Bricolage Grotesque). The app falls back to your system font if you are offline.

Project structure

campus-hub/
  index.html   the whole app: markup, styles and scripts
  README.md    this file

Limitations

• Data lives in one browser on one device, with no sync.
• No reminders or notifications yet.
• Expense splitting is equal between everyone in the group.
• The investment estimate is a simple calculation. Real returns change and are not guaranteed, and the app does not give financial advice.
• The 50/30/20 plan is a general guideline, not a rule for everyone.

Ideas for the future

• Unequal expense splits and a "settled" button
• Reminders for classes and tasks
• Install to home screen with offline support
• Export and import as a downloadable file
• Grade target calculator for the next semester

Contributing

Suggestions and improvements are welcome. Open an issue to describe an idea or a bug, or fork the repository and send a pull request.

License

This project is released under the MIT License. 

Author

Made by Vijnatha Bandi. Connect with me on GitHub: @Vijnatha Bandi