# Changes

## 0.15.34 — 2026-12-21

- Done no longer names an AI for an undo your PC took out by itself.
- Activity's Log shows the Feedback you sent again.
- A new task queued behind more than 25 others still says it starts in turn.
- Denying main's install no longer stops Codex from running that command in your tasks.
- On Windows, the files an AI lists for removal are removed when the project's folder path uses a short name or a mapped drive.
- On Linux, Claude's empty placeholder files no longer count as unsaved work.
- Allow once on Try it's card for main's install says main's packages install next.
- A stopped winget install that ended by itself no longer asks you to restart your PC.
- Taking pictures again after Stop the dev server no longer says it failed when there were no Try it steps to follow.

## 0.15.33 — 2026-12-20

- macOS is now marked Beta: it is built and tested, but not yet used on a real Mac.
- A new install that main needs asks on its own Allow on this PC card, and main's checks go on once you answer.
- Install on the "needs programs" card updates winget's list first and says so, and says who the program is installed for.
- Answering the last card in Needs you no longer leaves the next card hidden below the window.
- The Mac and Linux Uninstall also removes the empty GitHub line it left in your Git settings.
- Welcome back says an AI program the Uninstall removed is not installed, instead of not signed in.

## 0.15.32 — 2026-12-20

- A plan that an earlier version refused is checked once more after an update, instead of waiting until main moves.
- A plan whose checks cannot start is saved when main's own checks could not start for the same reason, so the task that adds the project's install can run.
- A sign-in file Codex was still writing when the PC read it is read again, instead of stopping the task on a question about Codex's settings.

## 0.15.31 — 2026-12-19

- A project whose install fails no longer blocks every task: the AI starts and is told the install's error, so a task that adds the missing package.json can run.
- A task whose start fails waits, instead of trying again every second and a half.
- A browser download cut short waits and tries again, instead of becoming a fix task.
- A new plan for a project without a .gitignore is saved, instead of refused over its installed packages.
- On Linux, a PC whose clock jumps (a virtual machine restored from a save) no longer takes a running AI for a leftover one.
- Try it asks for main's install on its one card and goes on once you answer.
- Firefox no longer offers to save a project's key as a password.
- Smaller fixes to Needs you, the window after its 12 hours, Ask for changes, planning and wording.

## 0.15.30 — 2026-12-18

- On Linux, a new project's package.json reaches main again. Claude's sandbox had added it to the files Git leaves out, so the project's checks and pictures ran without its packages.
- An AI reading each branch's newest commit no longer asks whether it publishes or deploys something.
- A project's commands file that names no install keeps the project's install, so main's checks run with their packages.
- A planning meeting's Add to it, on a project whose plan files hold no milestones, writes its plan instead of being refused at every Retry.

## 0.15.29 — 2026-12-18

- A package install the network refused waits and tries again by itself, instead of going back to the AI.
- A failed install's reason starts at a whole line.
- A project's header no longer says Preview running for another project's server.
- Stop the dev server takes a milestone's Try it pictures again too, and a look check's pictures show the thing it names.
- npm start is read as the project's start script.
- The red GitHub CLI warning goes once Add GitHub has installed it.
- Smaller fixes to Ask for changes, Needs you links, searches and installed packages.

## 0.15.28 — 2026-12-17

- On Linux, a Codex build no longer stops on a settings question when nothing changed its settings.
- A task whose package install fails shows the install's own error, and the AI fixing it gets the same.
- A milestone's Try it pictures wait while you use Try it, instead of failing.
- A milestone's look check is pictured with what it names scrolled into view.
- When a task's branch saved installed packages, asking for them to be taken out removes them all.
- A project whose tests use Playwright, installed before 0.15.27, downloads its browser once more so its checks can pass.
- When Codex renews its sign-in, the renewed sign-in is saved whole.
- A project added without a name is called by the name the dashboard shows, everywhere.
- A permission card counts the commands it shows, and Ask for changes names the round the task's row shows.
- Activity's Log leaves out the page's own records of a press.
- A costs card checked again keeps the picks you made.

## 0.15.27 — 2026-12-17

- When Codex renews its own sign-in during a task, it no longer stops to ask you, and the renewed sign-in is kept in Codex's own folder.
- No desktop notice comes while your dashboard is open and in front.
- Try it on a project with no home page yet opens nothing and says so: a later task adds it.
- A folder project's copy is called its backup copy everywhere.
- A task your PC blocked says your PC stopped it, with the AI's last report below.
- On Ubuntu, desktop notices come from AI Dev Assistant, with its logo.
- On Linux, a project whose tests use Playwright keeps the browser its install downloads, so its checks can pass.
- A link to one task's question opens Needs you at that card, and a press at the end of Your PC stays under the mouse.
- The sidebar lists your projects by name, the same after a restart.
- Where Claude reviews but cannot build on this PC, New task and Your PC say so plainly, once.
- A name ending in s takes only an apostrophe: "Recipe Notes' plan is done".
- A task's save leaves out the packages your PC installed.
- Activity's Log shows each press once, and its alerts start with a capital letter.
- In planning, a summary change whose costs stay the same goes on by itself, a plan keeps your reason when you chose other costs, and a project added from an empty folder gets its first tasks.
- A milestone's look check gets a Try it picture that shows what it names.

## 0.15.26 — 2026-12-17

- On Ubuntu 24.04 and newer, where the system's security settings stop Claude's sandbox from running commands, the setup window and Your PC say so: builds and fixes go to Codex, and Claude reviews and plans without running commands.

## 0.15.25 — 2026-12-17

- On Linux and a Mac, the browser that task sessions and Try it pictures use starts again: Chrome no longer stops on a temporary folder whose path was too long.
- A task's page starts beside Try it on another port when the project's own server reads PORT, so the task keeps its browser.
- A milestone check about something a page shows only once you use it gets its own Try it pictures when the page itself looks the same as at the last milestone.
- A page your server answers as not found, with nothing in it, is said as not found in a merge's pictures, never as a page that could not load.
- A project whose .claude is a file gets its Claude reviews again.
- Allow once on a card of several commands says they run now.

## 0.15.24 — 2026-12-16

- On Linux, Codex builds no longer stop on a Security question about the empty files its sandbox leaves, and a Codex session removes the ones it left.
- Activity's Log reads as plain sentences, without the PC's command names.
- On Linux where Claude's sandbox works, one session no longer clears another's sandbox files while it runs.

## 0.15.23 — 2026-12-16

- On Linux and a Mac, Codex builds again: its sandbox check now works with Codex 0.162.
- A planning meeting's next step shows from its top, not scrolled to its end.
- When no AI can build on your PC, the alert says why, instead of saying both AIs are resting at their limits.

## 0.15.22 — 2026-12-16

- After an update, an Add that failed opens Add project and says so, instead of waiting for ever.
- On a new Linux PC, the first reading of a project no longer takes Claude's empty sandbox stand-ins for the project's files.

## 0.15.21 — 2026-12-16

- On a new Linux PC without socat, adding a project works again: Claude's sandbox there no longer leaves empty files behind in your project or your home folder, whatever the session does.

## 0.15.20 — 2026-12-16

- A new Linux PC works from its first project. The home page and setup say what it needs first (curl, Git and socat), Claude's sandbox there leaves no empty files behind, and a failed Add says why, with Try again.
- Add a project opens at its top, and its folder example follows your computer. A PC with no Git settings file yet raises no false notice.
- Long projects keep growing: a plan of a dozen milestones and more takes new ones and can still be changed, its proofs and plan changes reach the page, and a plan saved during a build no longer stops it.
- A milestone whose next task waits for your approval says so on the Plan.
- A folder project's main check runs beside its work, and main takes a plan's own check of its commit instead of running it again.
- A look check that names light and dark brings a Try it picture in each mode.

## 0.15.19 — 2026-12-15

- When an AI's provider is too busy, a planning step tries once more by itself, or on Auto moves to the other AI at once, and says so in plain words.
- Planning fits plans of ten milestones and more. A meeting that cannot go on says so in Needs you and offers Start over.
- Publish: Set it up for me uses the key you saved for that site, and a host's waiting sign-in names the button on its page that ends it. A publish files task you rejected comes back with Add them as a task, and the Assistant offers Publish now only where your Plan does.
- When the network stops a milestone's install, your checks are not called failed: it tries again by itself.
- A fix stopped by a question goes on as that fix after your answer, and a task that needs your go-ahead waits for your Merge, even on Autopilot.
- Fewer false questions: long Codex sessions on Windows no longer ask about its settings, and a change your PC found itself is said as your PC's own finding.

## 0.15.18 — 2026-12-14

- A first project from idea to live site, tried on a real PC.
- Publish sends your site's build, never its source, and its live check reads the page's own scripts and styles. A site your PC could not reach is read again, never called down.
- Set it up for me says what the host's sign-in and the network really did.
- A project's missing programs install from its card, behind Allow once. Try it waits for its install answer, then goes on by itself.
- Milestone proofs picture each page their checks name, and Ready to merge shows the pages now and with the change.
- Saving a plan no longer reinstalls the project. The Assistant answers in plain words and names only real tasks and buttons.

## 0.15.17 — 2026-12-10

- Faster on your PC: projects work side by side on your PC's cores, an approval or a merge starts at once, and on Windows the assistant no longer slows down in the background.
- Publish has its own card, also a tab in a project's Settings: check the live site at any time, stop a host setup, and when a publish fails, see what happened step by step with its fix. GitHub Pages turns on in one press.
- A planning meeting reads the code your request touches and offers the size the request needs.
- On Autopilot, Needs you shows only real questions; what Autopilot approved is in Activity under By Autopilot.
- Fewer questions, for example for an approved install that a script runs. An install that downloads a test browser says so.
- Online access is hidden for now while the assistant on your PC is tuned.

## 0.15.16 — 2026-12-06

- Codex works as well as Claude: its file listings no longer stop to ask you. Codex works on your PC; Claude Code on the web stays for projects on GitHub.
- On Autopilot, your PC approves what it found when you added the project, the built-in browser, a safe new start command and a milestone whose automatic checks pass. The checks only you can judge stay open in Needs you.
- Adding a folder saves its first version, leaving sign-in files and files holding a key out.
- After you approve or answer, the next task starts at once.

## 0.15.15 — 2026-12-05

- Ordinary reads, searches, file writes and installs by Claude and Codex no longer stop to ask you.
- An empty project goes straight to its plan, and approved tasks show in Next up at once.
- Try it on your PC runs the newest version.
- Every Needs you card with technical words has Ask the Assistant.
- The project chat starts about twice as fast. Your PC looks for updates every hour, and the terms are shorter: you accept them once after this update.

## 0.15.14 — 2026-12-04

- Online access replaces Move online: your PC keeps your projects and its own dashboard, and Online access (in Your PC) lets you use that dashboard from your phone or another computer, on or off whenever you like.
- A project's page leads with Working now; Needs you cards say what is wrong and offer the button that fixes it.
- Projects without GitHub keep your own folder up to date after each merge (Folder sync, in Settings).
- Safer by default: every command an AI runs is read in full before it runs, installs run only on the files you approved, and the assistant's merges and saves never write outside a task's own Git data.
- Faster and steadier on Windows.
- Setup no longer stalls after Accept and start, Claude on your own API key is no longer held back by your plan's limit, and a new project folder keeps working after its first merge.

## 0.15.13 — 2026-10-30

- Move online again after Stay on this PC works, and Open my dashboard on its last screen closes it; Open your browser again opens even with the old tab still there.
- New task opens your project's Assistant. A project's page has Tasks and Milestones and Plan tabs, with Working now naming what is at work.
- The assistant starts its new version itself after an update. Mac and Linux open and close their windows as Windows does. An install without a screen shows its link.

## 0.15.12 — 2026-10-29

- After you take your PC offline from the online dashboard, the Opening AI Dev Assistant screen shows until your PC's own dashboard opens; Close this window on Move online's last screen closes it at once.

## 0.15.11 — 2026-10-29

- Your PC offers Move online alone when it was linked to your account before, even after a reinstall, and Ask to join otherwise. Move online no longer sends again the files your account already has; the opening screen shows above the install window.

## 0.15.10 — 2026-10-29

- After an Uninstall and reinstall, Move online works again with your existing account. Your PC offers Ask to join for anyone without an account. Welcome back shows only your current projects. Move online takes a few seconds instead of a minute.

## 0.15.9

- After Release, your PC's own dashboard always opens again: a PC that accepted the local and online terms at different times was wrongly treated as not set up, and its window said Reconnecting… forever.
- The Uninstall always removes the app. It keeps a backup of what it can and says in one line what it could not keep; a deleted project folder, a full disk or a slow backup never stops it.
- The window never waits forever: when your PC answers that something needs you, it shows that screen with its button; when your PC does not answer, it says so after a short wait.
- Update now refuses, with plain words, when it cannot save your work first, and always restarts once the new version is in place.
- Accepting newer online terms on the online dashboard lets your PC carry on.
- Bringing your records back after a reinstall says when a project's code history was already deleted, and never stops for it.

## 0.15.8

- The online dashboard opens in any browser after you sign in, with nothing to pair. A browser new to your account asks once for a 6-digit code we email you; a browser stays trusted until it goes 30 days without use.
- Can't use the code? "Email me a sign-in link instead" sends a one-use link that works for 15 minutes in that browser.
- Your account, Browsers you trust lists every trusted browser, with Remove and Sign out everywhere; each asks first.
- Move online no longer needs a code typed on your PC or a phone pairing: sign in, check the code on your PC matches, and the dashboard opens.
- Your project keys stay on your PC: every request to the dashboard is checked on your PC first, and a key is masked, and a file holding one is not sent.
- If your PC moved online with an earlier version, Release still takes it back to its own dashboard after this update.
- The online terms and Privacy page describe the new sign-in.

## 0.15.7

- One approval for the same commands: when a task's install and checks are the same as your project's own, you are asked once, not twice. Any doubt keeps the card, and the Assistant offers Allow only when it shows every command.
- Stop the dev server: when pictures cannot be taken because the dev server Open it started holds the project's address and no other port works, Needs you and the milestone card offer Stop the dev server.
- A paused project's items leave the Needs you count; they come back when you resume it.
- Files a check writes (test pictures, reports) are no longer saved into your project. Nothing is deleted: your PC sets them aside in the project's Git data.
- Pushes with the newest Git (2.56) can no longer move one of your local branches: your PC refuses the one Git setup where that could happen and says why. Pushes with Git 2.32 to 2.41 work again.
- Claude Code on the web: when it does not work with the Claude account signed in, its switch says why and to press Try again.
- The Assistant no longer shows an answer to a question that has moved on.

## 0.15.6

- Projects without GitHub: your answers to a task's question reach your PC again (Try again, Close it, your own words), and a button left on screen from an earlier question can no longer answer a newer one.
- Big plans: a plan file up to 1 MB is read whole, every phase and every job (a larger one is read in part and says so), and a planning meeting keeps only what it needs, so a large plan no longer stops it; if a meeting ever cannot save another step, it ends with Start over and keeps your answers.
- Milestones are accepted and published in the order of your plan; a later one that is ready waits for the earlier ones, and a milestone that cannot be proven says why in Needs you with Change current plan.
- Publishing on Windows: your PC runs the publish itself (an AI cannot publish from Windows yet), and a failed publish says why on its card with the button that fixes it. No live address is shown before your first publish.
- Needs you cards say in plain words who asks, why and what each button does; words that point elsewhere open that exact place; a paused project shows Resume; Stop the assistant says what it is still waiting for.
- The project page: Sync my folder (it was Bring the latest into my folder) is always at the right with a sync icon, a Working now line shows what your PC is doing, and the page no longer wobbles when you scroll.
- Planning: no project suggestions in Add project; a new plan starts as A whole product; you can type a folder path on the online dashboard; a folder without Git can be planned; once the plan is saved you are told to turn development ON, with the button; the planner's current step shows with its clock.
- Tasks: titles in plain words; an AI can have a tracked file removed by your PC; a command Claude's own guard refused is named, and asked about once it repeats.
- One project's stuck step no longer holds up your other projects.
- Mac and Linux: the Opening AI Dev Assistant screen shows at start, and the app icon reopens the dashboard.

## 0.15.5

- Your own plan is read the way you wrote it: one line per job from its tables and lists, never cut in the middle of a word, "Done when" only from your own words, and your on-hold items in Not now.
- A review of your plan lets you choose Apply or Ignore for each suggestion first; one button then writes the plan with your choices and says which AI writes it, how long it takes and how it is paid. Suggested lines no longer look like links. A plan written from your own plan keeps your milestones exactly: a suggestion you ignored is never written in, and no milestone is added.
- Saving a plan installs and checks once, not twice, when nothing changed meanwhile, and leaves one copy of your project instead of two.
- In the planning meeting no choice can change while its press is on its way, Stop always works, a waiting card always ends, and the cost line is gone. Areas you answered, now or in an earlier meeting, are green.
- Add project: Look for it runs one search at a time and stops spinning; only real settings are listed as keys; anything that needs you after Add is in Needs you; the Dev server line is green when it is ready.
- Settings, Keys: one list of the keys on your PC, and Add a key works when a key is already saved.
- Alerts are newest first on the online dashboard; First steps no longer shows a lone number; the go-ahead list refuses a change made on an outdated copy.
- Settings, Tools says how to add another tool: ask the project's Assistant.
- Words that are cut end at a whole word with "…", and the added page says which AI read your project.

## 0.15.4 — 2026-10-27

- Every button and setting shows your change the moment you press it, with words that say what it is doing, until
  your PC confirms it; a refusal puts it back with the reason. A press the dashboard did not take says "Not sent yet",
  and one your PC has not received says "Not delivered yet"; pressing again sends it once, never twice.
- The online dashboard sees its own presses again: after 40 presses it lost track of new ones, so settings flashed
  back, the rules list never arrived and Save stayed on "Saving…". A press's effect now shows with its answer.
- The planning meeting: the card you answered folds into one working card at once, with what your PC is doing, the
  time so far and Stop. Steps are no longer cut at a fixed time, and a quiet AI gets one more try by itself. Review it
  shows its findings. A goal written over several lines is read whole. Start over asks first and keeps your meeting.
  Your answers apply when you approve What I understood. Draft a plan now says plainly what it still asks.
- Saving an approved plan shows each step with its time: preparing, installing, each check, sending, saving on main.
- After your plan is published, one card in Needs you lists the tools, servers, skills, AI settings and checks your
  project offers, with Approve, Not now and Approve all; a key a task waits for is approved in Needs you too.
  Milestone 1's card shows every first task the planner proposed.
- When your plan chose a host, a question asks whether to turn Publish on: at the plan's publication, and once more
  at your next accepted milestone. It never guesses the host.
- Settings: the go-ahead list is in Permissions too; help lines no longer overlap; changing the dev server's port
  really starts it on that port, and Clear keeps its start command; results name what changed ("1 hour").
- Codex cloud: OpenAI's refusal is shown in its own words with what to do (for example two-step sign-in), with the
  legacy environments page your PC needs; a failed trial never reads as connected.
- Adding a project with its own plan starts in seconds and says plainly what it read.
- Keys stay hidden from every log, alert and screen, even when two of them overlap.

## 0.15.3 — 2026-10-26

- Adding a project that already has a plan: the planning screen shows your product's goal and one short line per
  milestone, says what it found and where, and recommends **Review it**, **Show me your plan** (tick the files that
  hold your plan) or **Start a new plan**, depending on what it could read.
- A newly added project always gets its planning meeting first, even when you approve it while Add is still reading,
  when the PC restarts during Add, or when the account had the project before; its first plan's publication lets the
  tasks start.
- Add project asks only what you decide at the start: no About or Checks and install sections, **Tasks and
  milestones** instead of Pace, and your PC's AI setup shown for all projects with links to change it in Your PC.
- **What needs your go-ahead first** now holds Autopilot: proposals and merges that touch a kind of change on your list
  wait for your approval; remove a kind to let it run without asking. The field suggests 14 ready-made kinds, each with what
  it covers, and refuses a kind already on the list.
- The planning meeting asks which pages to picture before and after each change, and asks when your choices
  contradict your project's own rules.
- Codex cloud checks your environment's name as you type it.
- The sign-in check names Claude's API-key way when you use it.

## 0.15.2 — 2026-10-26

- Planning a project that already has a plan reads that plan first and in full: its goal and its phases become the
  plan's goal and milestones.
- You can start a planning meeting before turning development on.
- A planning meeting takes up to 8 attached files, and a send that fails keeps what you typed and chose.
- Add project finds your existing copy, says when the folder you chose already holds one, and picks up the quick
  checks your project's CI runs.
- Claude Code on the web is greyed out while Claude uses your own API key, with a pointer to your Claude plan.
- Codex cloud asks for your environment's name and links to the right Codex settings page.
- Pages to show accepts pages with their own settings, such as `/?auto=west&seed=1`.
- The online dashboard sends far less: an open window no longer reads itself again and again, and unchanged lists are
  not sent twice.

## 0.15.1 — 2026-10-25

- Update now works even while new online terms wait for you to read them.
- Before and after pictures of a task's pages work without installing the project's packages first.
- Removing a project also removes its tools' sign-ins.
- The dashboard on your PC says once that online use is closed, shows the full terms without a second logo, and lays out Privacy as clearly as the website.

## 0.15.0 — 2026-10-25

- Allowing another browser or phone now means typing the 8 digits the new device shows.
- A browser allowed less than a day ago cannot allow others yet, and every new browser is announced.
- A check that never started because your PC was busy waits and tries again, instead of counting as a failure.
- A task folder held after an unconfirmed Windows start frees itself without restarting your PC.
- Milestone proofs work on large projects.
- Publishing is faster on Windows.
- Move online follows the sign-up setting.
- New online terms: email accounts and the locked online dashboard.
- The final audit also tightened checks for secrets and for changes merged together. It improved how Windows keeps tasks apart, and fixed chat and planning in the locked online dashboard.

## 0.14.24 — 2026-10-23

- Your PC keeps each picture and attachment in its own file, so its records stay small and fast.
- A project server's browser sign-in renews by itself.
- A task that needs a sign-in says so and offers **Sign in**.

## 0.14.23 — 2026-10-23

- Pictures, chat and attachments stay on your PC after it goes back from online.
- Every setting says what it does and its default.
- Move online sends your projects first.
- The words about what your PC sends and what the team can see are clearer.
- AIs keep temporary files in their own session folder.
- **New task** and **Plan** stay in a project's slim header.
- A chosen publish host stays chosen.
- A task's next question no longer shows an old result.

## 0.14.22 — 2026-10-23

- A task no longer stops to ask when an AI only reads where npm keeps its programs.
- Installing a program for the whole PC still needs your decision.

## 0.14.21 — 2026-10-23

- A task whose browser has no page yet starts without it and says why.
- A tool that cannot start offers **Start without it**.
- Publish, preview and Roll back each write one line in your PC's log when they start and end.

## 0.14.20 — 2026-10-23

- Presses on the online dashboard no longer fail because the PC locked its key between two requests.
- Move online opens the dashboard about twice as fast over a real internet connection.
- A project's MCP servers can use a web address, a key or a browser sign-in.
- A long-open dashboard reopens its browser storage by itself.

## 0.14.19 — 2026-10-23

- A new project on Autopilot keeps planning after its first plan.
- Stopping a cloud task keeps its link and says that the cloud keeps running, with **Continue** or **Bring it back to this PC**.
- The browser locks down the Assistant's drawings.
- A project can use its own MCP servers, scripts, folders and programs by path, with clearer states.
- Presses after Move online are not lost or answered twice.
- The Publish card does not pick **My own command** by itself.
- A GitHub Pages address keeps its path.

## 0.14.18 — 2026-10-22

- Move online takes about 1.5 seconds without a restart, as measured on our test PC.
- You can add phones after the move.
- Netlify previews and publishes were confirmed on a real account.
- A stopped preview offers **Try again**.
- The move keeps your email choice.
- **Bring it back to this PC**, **Waits for you** and the Railway token page were added.

## 0.14.17 — 2026-10-22

- **Update now** has one source for its update.
- A milestone is proved again after a fix that changed no files.
- A preview can ask for its missing files in a task.
- Netlify publishing works on an installed PC.

## 0.14.16 — 2026-10-22

- A milestone older than the project's checks says so once.
- A passing test whose file builds its name shows that cause.
- Test names are treated as plain text.

## 0.14.15 — 2026-10-22

- A marked milestone without checks waits for **Accept anyway**.
- A failed planning step offers **Start over**.
- **Looks right** answers at once.
- Planning sits beside finished work.
- Approval, build-size, preview and refused-command words are clearer.
- Going online is faster.

## 0.14.14 — 2026-10-22

- **Change something** and **Something's missing** change the planning meeting itself.
- Adding a feature works after you have answered one of the plan's decisions.
- A refused plan says what differed.

## 0.14.13 — 2026-10-22

- An open locked dashboard uses about 7 MB an hour instead of 17 to 38 MB while a task works.
- A milestone marked done by its reviewed task can publish.
- A planning meeting saved before an update continues on **Retry**.
- Adding a feature keeps your goal, go-ahead list and **Not now** choices.

## 0.14.12 — 2026-10-22

- **Add a feature** keeps the other milestones as they are and asks the AI to write only the new one.
- The AIs know which milestones your PC proves and which a task marks done.
- A stopped task says **Stopped by you**.
- Linux and Mac checks pass again.

## 0.14.11 — 2026-10-21

- Pressing the icon while the dashboard is open brings it forward instead of opening another window.
- A new project planned with **Write the plan** starts its tasks.
- You can choose a task's tools in **New task**, or change them after stopping a task.
- A failed GitHub call says which call failed and why.
- A task says you chose how it is built only when you did.

## 0.14.10 — 2026-10-21

- Going online opens the dashboard in about a second, as measured on our test PC.
- An open dashboard tab uses about one thousandth of the data it used before, in our measured hour.
- You can try a milestone online before accepting it, or download it as an app.
- The sign-in page has clear **Forgot your password** and **Ask to join** links.
- A PC taken offline works again at once.
- A short network error no longer stops a moved PC's work.
