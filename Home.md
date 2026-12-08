<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TipTracker — Outline Report</h1>
<ul>
<li><strong>Course:</strong> Mobile App Development</li>
<li><strong>Developer:</strong> Natasha Merangoli Pounds</li>
<li><strong>Application:</strong> TipTracker, a shift and tip tracking app for restaurant servers</li>
<li><strong>Language / Platform:</strong> Java · Android (Android Studio)</li>
<li><strong>GitHub Repository:</strong> <a href="https://github.com/NatKhaos/Tip.Tracker">https://github.com/NatKhaos/Tip.Tracker</a></li>
<li><strong>README:</strong> <a href="https://github.com/NatKhaos/Tip.Tracker/blob/master/README.md">https://github.com/NatKhaos/Tip.Tracker/blob/master/README.md</a></li>
<li><strong>Wiki:</strong> <a href="https://github.com/NatKhaos/Tip.Tracker/wiki">https://github.com/NatKhaos/Tip.Tracker/wiki</a></li>
</ul>
<hr>
<p>This report outlines the TipTracker application developed this term. It covers what the app is, the problem it solves, the platform it runs on, how the front end and back end work, its features, and its screen design.</p>
<hr>
<h3>I. Project Description</h3>
<ul>
<li><strong>A. Overview</strong>
<ol>
<li>TipTracker is an Android app that lets restaurant servers and bartenders log each shift and the tips they earn.</li>
<li>Users record hours worked, cash tips, credit card tips, and tip-outs, and the app totals them automatically.</li>
</ol>
</li>
<li><strong>B. Purpose</strong>
<ol>
<li>Give tipped workers one simple place to track their real income.</li>
<li>Replace notebooks, notes apps, and guesswork with organized records.</li>
</ol>
</li>
<li><strong>C. Target Users</strong>
<ol>
<li>Servers, bartenders, bussers, and other tipped restaurant staff.</li>
<li>Workers who want to budget, check their pay, or prepare for taxes.</li>
</ol>
</li>
</ul>
<h3>II. Problem Addressing</h3>
<ul>
<li><strong>A. The Problem</strong>
<ol>
<li>Tipped income changes every shift, so it is hard to know what you really earn.</li>
<li>Cash tips are easy to forget and are often never written down.</li>
<li>Tip-outs to bussers, bartenders, and the kitchen lower take-home pay but are rarely tracked.</li>
<li>Without records, budgeting and reporting tips at tax time are difficult.</li>
</ol>
</li>
<li><strong>B. The Solution</strong>
<ol>
<li>Fast shift entry right after clocking out, in under a minute.</li>
<li>Automatic totals: net tips, total earnings, and effective hourly rate.</li>
<li>Weekly and monthly summaries that show trends.</li>
</ol>
</li>
<li><strong>C. Value Provided</strong>
<ol>
<li>Clear picture of income for budgeting.</li>
<li>An accurate record for tax reporting.</li>
<li>Insight into which shifts and days earn the most.</li>
</ol>
</li>
</ul>
<h3>III. Platform</h3>
<ul>
<li><strong>A. Operating System</strong>
<ol>
<li>Android (minimum SDK: API 24 / Android 7.0 — adjust to match the project).</li>
</ol>
</li>
<li><strong>B. Development Tools</strong>
<ol>
<li>Language: Java</li>
<li>IDE: Android Studio</li>
<li>Testing: Android Emulator (Pixel device profile) and physical device</li>
<li>Version Control: Git and GitHub</li>
</ol>
</li>
<li><strong>C. Devices</strong>
<ol>
<li>Android phones (primary)</li>
<li>Android tablets (supported layout)</li>
</ol>
</li>
</ul>
<h3>IV. Front-End / Back-End Support</h3>
<ul>
<li><strong>A. Front End (User Interface)</strong>
<ol>
<li>Built with XML layouts and four Java Activities: MainActivity (dashboard), AddShiftActivity, HistoryActivity, and SummaryActivity.</li>
<li>Material Design components (buttons, cards, text fields, toggle buttons).</li>
<li>RecyclerView with a custom ShiftAdapter to display the list of past shifts.</li>
</ol>
</li>
<li><strong>B. Back End (Data and Logic)</strong>
<ol>
<li>Local database: SQLite, managed by a ShiftDbHelper class (Android's built-in SQLiteOpenHelper) that handles create, read, update, and delete.</li>
<li>Java classes handle calculations: Shift (net tips, total, hourly rate) and ShiftSummary (weekly, monthly, and all-time totals).</li>
<li>SharedPreferences saves the weekly goal and remembers the last job and hourly wage entered.</li>
<li>CsvExporter class writes shift data to a CSV file through Android's "Save as" screen (Storage Access Framework), so no storage permissions are needed.</li>
<li>Data stays on the device, so no internet connection is required.</li>
</ol>
</li>
<li><strong>C. Data Model (Shift record)</strong>
<ol>
<li>Date, job/restaurant, and shift type (lunch, dinner, double, brunch, other)</li>
<li>Hours worked and hourly wage</li>
<li>Gross sales and net sales</li>
<li>Cash tips and credit card tips</li>
<li>Tip-out amount</li>
<li>Notes (section, events, slow/busy)</li>
</ol>
</li>
<li><strong>D. Future Back-End Options</strong>
<ol>
<li>Cloud backup (for example, Firebase) so data is not lost if the phone is replaced.</li>
</ol>
</li>
</ul>
<h3>V. Functionality</h3>
<ul>
<li><strong>A. Core Features</strong>
<ol>
<li><strong>Add Shift:</strong> enter the date, job, shift type, hours, wage, gross and net sales, cash tips, card tips, tip-out, and notes.</li>
<li><strong>Shift History:</strong> scrollable list of all logged shifts.</li>
<li><strong>Edit / Delete Shift:</strong> tap any shift to fix mistakes or remove it.</li>
<li><strong>Automatic Calculations:</strong>
<ul>
<li>a. Net tips = cash tips + card tips − tip-out</li>
<li>b. Total earnings = (hours × wage) + net tips</li>
<li>c. Effective hourly rate = total earnings ÷ hours</li>
<li>d. Tip % = (cash tips + card tips) ÷ net sales × 100 (uses gross sales if net sales is blank)</li>
</ul>
</li>
</ol>
</li>
<li><strong>B. Tracking Features</strong>
<ol>
<li><strong>Weekly Goal:</strong> set an earnings goal; the home screen shows a progress bar and how much is left.</li>
<li><strong>Multiple Jobs:</strong> tag each shift with a job; the app suggests jobs already used, and the Summary screen can filter by job.</li>
<li><strong>Summary:</strong> week, month, and all-time totals, gross and net sales, average tip %, averages per shift and per hour, and best-earning day.</li>
<li><strong>Live Preview:</strong> shows total, net tips, hourly rate, and tip % while entering a shift.</li>
</ol>
</li>
<li><strong>C. Convenience Features</strong>
<ol>
<li><strong>Search:</strong> find shifts by month, day, date, job, shift type, or notes.</li>
<li><strong>Export to CSV:</strong> a small download button on the History screen saves shifts to a spreadsheet file for taxes or records.</li>
<li><strong>Dark Mode:</strong> colors switch automatically with the phone's dark mode setting.</li>
</ol>
</li>
</ul>
<h3>VI. Design (Wireframes)</h3>
<ul>
<li><strong>A. Design Goals</strong>
<ol>
<li>Simple and fast. A server should be able to log a shift with tired hands at the end of the night.</li>
<li>Large buttons, clear numbers, and few screens.</li>
<li>Emerald green and gold color scheme (money colors), rounded cards, icons on buttons, and a custom coin app icon.</li>
</ol>
</li>
<li><strong>B. Screens</strong>
<ol>
<li><strong>Home / Dashboard:</strong> greeting, this week's earnings, weekly goal progress bar, quick stats (per hour, tip %, net tips), last shift, and buttons.</li>
<li><strong>Add / Edit Shift:</strong> form grouped into Shift info, Sales, and Tips cards, with shift-type chips, a job dropdown, and a live preview.</li>
<li><strong>Shift History:</strong> search bar, export button, and shift cards showing the date, job, hours, total, and tip % badge.</li>
<li><strong>Summary:</strong> Week / Month / All toggle, job filter, total earned, and detailed stats.</li>
</ol>
</li>
<li><strong>C. Wireframe Sketches</strong></li>
</ul>
<pre><code> ┌──────────────────────┐   ┌──────────────────────┐
 │   TipTracker          │   │  &lt; Add Shift         │
 │──────────────────────│   │──────────────────────│
 │  This Week           │   │ Date      [11/30/26] │
 │  $642.50             │   │ Shift     [Dinner ▼] │
 │  Avg $24.71 / hr     │   │ Hours     [ 6.5    ] │
 │──────────────────────│   │ Wage      [ 4.25   ] │
 │  Last Shift          │   │ Cash Tips [ 85.00  ] │
 │  Sat · Dinner $168   │   │ Card Tips [ 112.00 ] │
 │                      │   │ Tip-Out   [ 22.00  ] │
 │   [ + ADD SHIFT ]    │   │ Notes     [        ] │
 │──────────────────────│   │                      │
 │ Home History Summary │   │      [  SAVE  ]      │
 └──────────────────────┘   └──────────────────────┘
      Home / Dashboard            Add / Edit Shift

 ┌──────────────────────┐   ┌──────────────────────┐
 │  Shift History       │   │  Summary             │
 │──────────────────────│   │──────────────────────│
 │ ┌──────────────────┐ │   │  [ Week ] [ Month ]  │
 │ │ Sat 11/28 Dinner │ │   │                      │
 │ │ 6.5 hrs   $168   │ │   │ Total     $642.50    │
 │ └──────────────────┘ │   │ Shifts    5          │
 │ ┌──────────────────┐ │   │ Hours     26.0       │
 │ │ Fri 11/27 Double │ │   │ Avg/Shift $128.50    │
 │ │ 10 hrs    $241   │ │   │ Avg/Hour  $24.71     │
 │ └──────────────────┘ │   │ Best Day  Saturday   │
 │          ...         │   │                      │
 │──────────────────────│   │──────────────────────│
 │ Home History Summary │   │ Home History Summary │
 └──────────────────────┘   └──────────────────────┘
       Shift History                 Summary
</code></pre>
<h3>VII. Development Timeline &amp; Changelog</h3>
<ul>
<li><strong>A. Milestones</strong>
<ol>
<li>Original project idea (mobile game) selected — <em>early term</em></li>
<li>Project changed from a game to TipTracker, a shift and tip tracker for servers — <em>October 2026</em></li>
<li>Outline report and wireframes completed — <em>December 2026</em></li>
<li>Core features coded in Java (Add Shift, History, calculations) — <em>December 2026</em></li>
<li>Testing in the Android Emulator and final submission — <em>December 2026</em></li>
</ol>
</li>
<li><strong>B. Version Changelog</strong></li>
</ul>

Status | Version | Date | Changes
-- | -- | -- | --
Previous | v0.1 | Oct 2026 | Project changed from a mobile game to TipTracker; app concept and target users defined.
Previous | v0.2 | Dec 2026 | Outline report, data model, and wireframes added to the README and Wiki.
Previous | v1.0 | Dec 2026 | Core app built in Java: Add/Edit Shift, Shift History, Summary screen, and SQLite database; tested in the Android Emulator.
Current | v1.1 | Dec 2026 | New look; gross/net sales; tip %; weekly goal; multiple jobs; history search; CSV export.
Future | v1.2 | Planned | Earnings charts on the Summary screen; reminder to log a shift; browser demo link (Appetize) in the README.
Future | v2.0 | Planned | Cloud backup so data is not lost when changing phones; manual dark mode switch.


<h3>VIII. Changes in This Update (v1.0 → v1.1)</h3>
<ul>
<li><strong>A. Design Changes</strong>
<ol>
<li>Replaced the default look with an emerald green and gold color theme.</li>
<li>Added rounded cards, a gradient header, and icons on buttons.</li>
<li>Added a custom app icon (gold coin with a dollar sign).</li>
<li>Added automatic dark mode that follows the phone's setting.</li>
<li>Redesigned the Add Shift form into Shift info, Sales, and Tips sections with tap-to-select shift type chips.</li>
</ol>
</li>
<li><strong>B. New Features</strong>
<ol>
<li><strong>Gross and net sales</strong> fields on each shift.</li>
<li><strong>Tip percentage</strong> for each shift and an average tip % on the Home and Summary screens.</li>
<li><strong>Weekly goal</strong> with a progress bar on the Home screen.</li>
<li><strong>Multiple jobs</strong>: a job field with suggestions, and a job filter on the Summary screen.</li>
<li><strong>Search</strong> on the Shift History screen (month, day, job, shift type, notes).</li>
<li><strong>Export to CSV</strong> button on the Shift History screen.</li>
</ol>
</li>
<li><strong>C. Technical Changes</strong>
<ol>
<li>Database upgraded from version 1 to version 2 (new job, gross sales, and net sales columns) without deleting existing shifts.</li>
<li>Added the CsvExporter class and new helper methods for tip %, goals, and search.</li>
<li>Updated the Shift, ShiftSummary, ShiftDbHelper, and ShiftAdapter classes and all screen layouts.</li>
</ol>
</li>
</ul>
<h3>IX. How to Run the App</h3>
<ol>
<li>Clone this repository: <code>git clone https://github.com/NatKhaos/Tip.Tracker.git</code></li>
<li>Open the project folder in Android Studio.</li>
<li>Let Gradle sync finish.</li>
<li>Select an emulator (for example, Pixel 7, API 34) or connect an Android phone.</li>
<li>Click <strong>Run ▶</strong>.</li>
</ol>
<h3>X. References</h3>
<ul>
<li>Android Developers. (n.d.). <em>Save data using SQLite.</em> https://developer.android.com/training/data-storage/sqlite</li>
<li>Android Developers. (n.d.). <em>Material Design for Android.</em> https://developer.android.com/develop/ui/views/theming/look-and-feel</li>
<li>GitHub. (n.d.). <em>Hello World.</em> https://docs.github.com/en/get-started/start-your-journey/hello-world</li>
</ul></body></html><!--EndFragment-->
</body>
</html>