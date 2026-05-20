# L09 Copilot Chat I: Install, Connect, and Build Space Invaders

**Name:** Hein Thu Nyi Nyi_

**Student ID:** 25028720_

---

## Session overview


| Part | Topic                                                  | Time             |
| ------ | -------------------------------------------------------- | ------------------ |
| 1    | Install Copilot Chat and Live Server                   | 10 min           |
| 2    | Authenticate to GitHub Copilot Student                 | 10 min           |
| 3    | Talking to Copilot Chat: slash, @, file context, modes | 20 min           |
| 4    | Auto model selection and your premium-request budget   | 10 min           |
| 5    | Mission A: scaffold the player ship                    | 15 min           |
| 6    | Mission B: invaders, marching, and combat              | 20 min           |
| 7    | Mission C: polish (your choice)                        | 10 min           |
|      | Reflection                                             | 5 min            |
|      | **Total**                                              | **~1 hr 40 min** |

> **Before you start:** You need a GitHub account linked to GitHub Education so you can use the free **GitHub Copilot Student** plan. If you cannot get Copilot access, skip ahead to **Appendix B. Ollama fallback** and use that path instead. Nothing else needs to be installed: Copilot Chat lives inside VS Code, and Live Server runs as a VS Code extension.

---

## Part 1. Install Copilot Chat and Live Server (10 min)

### Concept

**GitHub Copilot Chat** is a chat panel that lives inside VS Code, connected to a **language model** [the AI behind the chat, the same kind of system that powers ChatGPT, Claude, or Gemini]. You talk to it the same way you would talk to ChatGPT, except it has access to your open files and can propose edits directly into your editor. Behind the scenes, every turn is sent to one of several models (GPT-5, Claude Sonnet, Gemini, and so on). On the default **Auto** setting, GitHub picks the cheapest model that can do the job ([GitHub Copilot Chat docs](https://docs.github.com/en/copilot/how-tos/use-chat/use-chat-in-ide), [VS Code Copilot Chat overview](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)).

**Live Server** is a small VS Code extension that acts as a **local server** [a small program that serves your files to the browser as if they were on a real website] at `http://127.0.0.1:5500`, and reloads the browser tab every time you save. Opening `index.html` straight from disk (a URL that starts with `file:///...`) works for very simple pages but breaks features the browser only allows on real web addresses, such as keyboard focus and loading code from other files. Live Server gives you a real address without needing to set anything up.

### Exercise 1A. Install both extensions (5 min)

1. In VS Code, open the **Extensions** view (`Ctrl+Shift+X`).
2. Search **GitHub Copilot Chat** (publisher: GitHub). Click **Install**. Reload if asked.
3. Search **Live Server** (publisher: Ritwick Dey). Click **Install**.
4. Press `Ctrl+Alt+B` to open the **Secondary Side Bar** on the right. This is where the Copilot Chat panel lives.
5. Look at the bottom-right of the VS Code status bar. You should see a **Go Live** button. That is Live Server.

> A strikethrough or warning on the Copilot status bar icon is normal until you sign in. You will fix that in Part 2.


| Check                                                | Done |
| ------------------------------------------------------ | ------ |
| GitHub Copilot Chat installed                        | Done |
| Live Server installed                                | Done |
| Copilot Chat panel appears in the Secondary Side Bar | Done |
| **Go Live** button visible in the status bar         | Done |

---

### Exercise 1B. Create the lesson folder (5 min)

1. Create a new folder for today's work. On Windows: `C:\Users\<your user>\Documents\c240\lesson09`. On macOS or Linux: anywhere under your home directory, for example `~/c240/lesson09`.
2. In VS Code: `File > Open Folder...` and select that folder.

This folder is now your **workspace**, the name VS Code gives to the folder it currently has open. A folder on disk is a directory. A workspace is the folder VS Code is treating as your project root. For this lesson the two are the same thing.

---

## Part 2. Authenticate to GitHub Copilot Student (10 min)

### Concept

Copilot Chat does not have its own login. It uses your GitHub sign-in inside VS Code, and inherits whatever Copilot plan that GitHub account is on. Once you are signed in, the chat panel becomes interactive and you can pick a model.

There is no free fallback inside Copilot Chat. If your GitHub account does not have an active Copilot subscription (Student, Pro, or paid), the chat panel will not let you send prompts. If that is your situation, jump to **Appendix B. Ollama fallback** before continuing.

### Exercise 2A. Sign in via device-code flow (5 min)

1. Open the **Secondary Side Bar** (`Ctrl+Alt+B`). The Copilot Chat panel lives there.
2. If you are not signed in, click **Sign in to GitHub** in the chat panel.
3. A browser tab opens at `github.com/login/device` (or a direct sign-in page). If VS Code shows a device code, enter it and click **Continue**.
4. Click **Authorize GitHub for VS Code**.
5. Return to VS Code. The Copilot icon in the status bar should no longer show a warning, and the chat input should accept text.

> If you cannot get Copilot access through GitHub Education, notify your lecturer and go to **Appendix B**. Do not waste time trying to bypass the gate.

### Exercise 2B. Confirm Auto is your default model (5 min)

1. Click into the Copilot Chat input box.
2. At the bottom of the input, click the **model picker** dropdown.
3. If **Auto** is shown, select it. If **Auto** is not offered for your account, select **GPT-5-mini** or **GPT-4.1** instead.

> Auto is the recommended choice for this lesson because the whole point of Part 4 is to observe how Auto routes different prompts to different models. If you cannot use Auto, pick one model and stay on it.

---

## Part 3. Talking to Copilot Chat (20 min)

### Concept

Copilot Chat exposes four ways to shape a conversation:


| Mechanism                         | What it is                                                                                           | When you use it                                       |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------- |
| **Slash commands** (`/`)          | Quick actions:`/clear`, `/explain`, `/fix`, `/tests`, `/new`                                         | Common single-purpose operations                      |
| **Chat participants** (`@`)       | Specialists that know about a topic:`@vscode`, `@workspace`, `@newWorkspace`, `@terminal`, `@github` | When you need topic-specific context                  |
| **File context** (attached files) | Specific files passed to the AI so it can read the actual code, instead of guessing                  | Almost always. The cheapest and most accurate option. |
| **Modes**                         | **Ask** answers, **Plan** outlines, **Agent** proposes edits                                         | Match the mode to your intent                         |

Slash commands and `@` participants are listed by name in VS Code but not explained inline, so the tables below act as your cheat sheet ([VS Code Copilot Chat docs](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)).

### Exercise 3A. Slash and @ scavenger hunt (5 min)

1. Click into the Copilot Chat input. Type `/` and read the list. **Do not run any command.** Press Escape.
2. Now type `@` and read the list. Press Escape.
3. Open the Command Palette with `Ctrl+Shift+P` and type `Chat:` to see chat-related VS Code actions. Press Escape.
4. Click the **mode selector** at the bottom-left of the chat input and switch between **Agent**, **Ask**, and **Plan**. Leave it on **Ask** when you are done.

**Common slash commands**


| Command    | What it does                                                                  |
| ------------ | ------------------------------------------------------------------------------- |
| `/clear`   | Start a new chat session (same as the`+` button at the top of the chat panel) |
| `/explain` | Explain the selected code or referenced file                                  |
| `/fix`     | Suggest a fix for problems in the selected code                               |
| `/tests`   | Generate unit tests for the selected code                                     |
| `/new`     | Scaffold a new project or file from a description                             |

**Common chat participants**


| Participant     | What it does                                                          |
| ----------------- | ----------------------------------------------------------------------- |
| `@vscode`       | Answers questions about VS Code itself: settings, commands, shortcuts |
| `@workspace`    | Knows about all code in your currently open folder                    |
| `@newWorkspace` | Helps scaffold a brand-new project                                    |
| `@terminal`     | Answers questions about the integrated terminal and shell commands    |
| `@github`       | Queries GitHub: repos, issues, pull requests                          |

The exact list depends on which extensions you have installed.

---

### Exercise 3B. Attach a file as context (10 min)

The single most useful thing Copilot Chat lets you do is **attach a file** to your prompt. Without an attached file, the model has to guess what you mean. With one, it reads the actual code.

Just above the chat input you will see two things:

- A **`+` button** (Add Context). Click it to add files, folders, or other context manually.
- A **chip** for the file you currently have open in the editor, for example `<> hello.html`. Click that chip once to attach the file (it will then show an `×` you can click to detach).

> The `+` **inside** the chat input adds context to the current prompt. The `+` at the **top** of the chat panel starts a brand-new chat session. They look similar. Keep them straight.

1. In your `lesson09` folder, create a file called `hello.html`. Paste this in and save:

   ```html
   <!DOCTYPE html>
   <html>
   <head><title>Hello</title></head>
   <body>
     <h1>Hello from C240</h1>
     <p>This is my first Copilot Chat test.</p>
   </body>
   </html>
   ```
2. Make sure `hello.html` is the active editor tab. In the chat input, click the `hello.html` chip so it shows the `×` (now attached). Send:

   ```
   What does this file do?
   Ans: This is a simple HTML test page that displays two lines of text in a browser:

   A heading: "Hello from C240"
   A paragraph: "This is my first Copilot Chat test."
   It's the first exercise file from the lesson worksheet — created in Part 3, Exercise 3B to practice attaching a file to Copilot Chat prompts and comparing how the AI responds with and without file context.
   ```
3. Read the reply. Note which model handled the turn. The model name is shown above the response.
4. Now run the same idea **without** an attached file. Click the `+` at the top of the chat panel to start a fresh chat session, then detach the suggested chip if one appears. Send:

   ```
   What does hello.html do?
   Ans: What hello.html does
   Defines a simple HTML page.
   Shows a browser title of Hello.
   Displays a heading: Hello from C240.
   Displays a paragraph: This is my first Copilot Chat test.
   So opening hello.html in a browser will render that heading and paragraph on a blank page.
   ```

Compare the two replies. Notice the difference in how the model handles the request when it cannot read the file directly.

> Attaching the specific file is cheaper, faster, and more accurate than `@workspace`, which scans the whole folder. Use `@workspace` only when you genuinely need a whole-project answer.

---

### Exercise 3C. Modes: Ask, Plan, Agent (5 min)

Copilot Chat has three modes. Switch between them with the **mode selector** at the bottom-left of the chat input.


| Mode      | What happens                                                                                                                                                                                                                                                                                 |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Ask**   | Plain answer in chat. No file changes. Use when you have a question.                                                                                                                                                                                                                         |
| **Plan**  | Ordered, step-by-step plan of what would be done. Still no file changes. Use to think through a task before editing anything.                                                                                                                                                                |
| **Agent** | Proposes a**diff** [a list of the exact lines a tool wants to add, change, or remove], shown as coloured highlights in the editor. Each highlighted block is called a **hunk** [one continuous block of changed lines in the diff]. Agent may also run tools. Use when you are ready to act. |

1. With `hello.html` still attached, switch to **Plan** mode and send:

   ```
   Add a button below the paragraph that pops up an alert saying "Hi!" when clicked.
   Ans: <!DOCTYPE html>
   <html>
   <head>
       <title>Hello</title>
   </head>
   <body>
       <h1>Hello from C240</h1>
       <p>This is my first Copilot Chat test.</p>
       <button onclick="alert('Hi!')">Click Me</button>
   </body>
   </html>
   ```
2. Read the plan. **Do not switch to Agent yet.**
3. Now switch to **Agent** mode and send the same prompt again. You should see a diff overlaid on `hello.html`.
4. Review the diff. In the editor, hover any changed region and click **Keep** (accept that hunk) or **Undo** (reject it). In the chat panel, you can also click **Keep** on the response to accept **all** pending changes at once.
5. Accept the change, save the file (`Ctrl+S`), then right-click `hello.html` and choose **Open with Live Server**. Click the button and confirm the alert appears.

> The diff is your safety net. The model is fast but it is not always right. Read every diff before accepting.

---

## Part 4. Auto model selection and your premium-request budget (10 min)

### Concept

When you stay on **Auto**, GitHub sends every turn to the cheapest model that can plausibly handle the request: a **lightweight model** [a smaller, faster, cheaper model, good for simple edits and short answers] for routine work, a **heavier model** [a larger, slower, more expensive model, used when the task needs real reasoning or multi-file edits] for harder prompts.

This matters because GitHub Copilot Student is **metered** [counted and capped, so you have a fixed monthly allowance and not unlimited use]. The Student plan allows roughly **300 premium-model requests per month** [a premium-model request is one chat turn that Auto sent to a heavier model]. Once you run out, you stay on lightweight models until the budget resets. GitHub adjusts these numbers from time to time, so check the current docs rather than relying on what you heard from a senior ([GitHub Copilot plans](https://docs.github.com/en/copilot/about-github-copilot/plans-for-github-copilot), [About premium requests](https://docs.github.com/en/copilot/managing-copilot/monitoring-usage-and-entitlements/about-premium-requests)).

Two practical consequences:

- **Clarity is cheap. Vagueness is expensive.** A specific prompt with an attached file often gets routed to a light model and answered in one turn. A vague prompt with no context often forces Auto to pick a heavier model, and you may still need follow-ups.
- **Start fresh sessions between unrelated tasks.** A long, bloated chat history is more expensive to process than a clean one. The `+` button at the top of the chat panel (or `/clear`) starts a new session.

### Exercise 4A. Watch the model line (10 min)

1. Click the `+` at the top of the chat panel to start a clean session.
2. Send these three prompts one at a time, each in **Ask** mode, no attached file. Record which model handled each.


| # | Prompt                                                                                                                           | Model**Auto** picked |
| --- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| 1 | `What does the keyword "const" do in JavaScript?`                                                                                |                      |
| 2 | `Explain the difference between requestAnimationFrame and setInterval, and when each is appropriate for a browser game loop.`    |                      |
| 3 | `Write a complete, working HTML5 canvas snake game in a single index.html with arrow-key controls, score, and game-over screen.` |                      |

> The model picker also lets you **override** Auto manually. You will do this in Part 7 if the polish work needs a heavier model than Auto is willing to spend.

---

## Part 5. Mission A: scaffold the player ship (15 min)

### The brief (recap from the slides)

> Retro Arcade Co. opens at 8 pm tonight. The Space Invaders cabinet just broke. The owner needs a browser-playable version: a single `index.html`, working by end of class. You will not type the game by hand. You will direct Copilot Chat to write it for you. Stay on **Auto**. Read every diff. Ship it.

You will build the game across three missions. Each mission focuses on one slice of the game. Splitting the work like this means that when something breaks, you only need to look at the most recent change, not the whole game.

### Concept: reading a diff

When you use Agent mode, Copilot does not change your file straight away. It shows you a diff, which appears as coloured highlights inside the editor.

You then decide what to do with each change:


| Where you click            | What happens                                              |
| ---------------------------- | ----------------------------------------------------------- |
| **Keep** on a single hunk  | That one change is applied to the file.                   |
| **Undo** on a single hunk  | That one change is thrown away.                           |
| **Keep** in the chat panel | All pending changes across all files are applied at once. |
| **Undo** in the chat panel | All pending changes are thrown away.                      |

Use per-hunk **Keep** when the diff is mixed (some good parts, some wrong). Use the chat-panel **Keep** when you have read the whole diff and you are happy with all of it.

> The diff is your safety net. Always read it before clicking Keep. The model is fast, but it is not always right.

### Exercise 5A. Build the scaffold (15 min)

**Goal:** a single web page with a black drawing area and a small white ship at the bottom that slides left and right when you hold the arrow keys.

1. In VS Code, check that your `lesson09` folder is the open workspace. The Explorer panel on the left should show `LESSON09` at the top.
2. Open the Copilot Chat panel (`Ctrl+Alt+B` if it is hidden). At the bottom of the chat input, confirm the model selector still shows **Auto**.
3. Switch the chat mode to **Plan**. The mode selector is at the bottom-left of the chat input.
4. Click into the chat input and paste this prompt exactly:

   ```
   Create a single index.html file with plain JavaScript. Use an HTML5 canvas 800 pixels wide and 600 pixels tall with a black background. Draw a small white rectangle near the bottom centre to act as the player ship. When the left or right arrow key is held down, the ship should move smoothly in that direction. Use requestAnimationFrame for the animation loop. No frameworks. No external libraries.
   ```

   Press Enter to send.
5. Copilot replies with an ordered plan. Read it from top to bottom. You do not need to understand every detail; just check that the plan mentions a **canvas** [a rectangular drawing area inside a web page], a black background, a player rectangle, arrow-key handling, and an **animation loop** [code that runs many times per second to redraw the screen so things appear to move].
6. Switch the mode selector to **Agent**. Click into the chat input, press the **up arrow** key on your keyboard to bring back your previous prompt, and press Enter to send it again.
7. After a few seconds, a new file called `index.html` appears in the Explorer panel. Copilot's proposed code shows up as a diff in the editor. Scroll through it once. Look for:

   - A `<canvas>` [an HTML element that creates a rectangular drawing area on the page] tag with width 800 and height 600.
   - A black colour fill.
   - Some code that listens for `ArrowLeft` and `ArrowRight`.
8. In the chat panel, next to Copilot's reply, click the **Keep** button. This accepts all the proposed changes at once.
9. Save the file with `Ctrl+S`.
10. Make sure `index.html` is the active tab in the editor. Click the **Go Live** button at the bottom-right of the VS Code status bar. A browser tab opens at `http://127.0.0.1:5500/index.html`. You should see a black rectangle with a small white ship near the bottom.
11. Click on the browser window once to give it keyboard focus, then hold the **left arrow** and **right arrow** keys. The ship should slide in the direction you press.

**If something is wrong** (no ship, ship does not move, page is blank):

a. Switch the chat mode back to **Plan**.

b. Above the chat input, click the `index.html` chip so it shows an `×` symbol. The file is now attached to your next prompt.

c. Describe the problem in plain English, for example: *"The ship does not move when I press the arrow keys. Please fix it."*

d. Read the plan, switch to **Agent**, send the prompt again (up arrow, Enter), read the diff, click **Keep**, save, and test in the browser again.

**Checkpoint**


| Item                                                                                                                                                           | Result |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| Ship is visible on a black**canvas**                                                                                                                           |        |
| Ship moves left when I hold`ArrowLeft`                                                                                                                         |        |
| Ship moves right when I hold`ArrowRight`                                                                                                                       |        |
| No red errors in the**browser console** [a developer panel inside the browser that shows error messages; press `F12` to open it, then click the "Console" tab] |        |

---

## Part 6. Mission B: invaders, marching, and combat (20 min)

### Concept: why three prompts, not one

A capable AI model can produce the whole mission in a single reply. The problem with that approach is this: if any small part of the result is broken, you have to either accept a tangled mess or unpick it line by line. Three smaller diffs are easier to read, easier to test, and easier to roll back.

You will send three prompts in order:


| # | Prompt focus                                                                  |
| --- | ------------------------------------------------------------------------------- |
| 1 | Add the invaders (what they look like, where they sit on the canvas)          |
| 2 | Marching movement (side-to-side, drop one row at the edge, reverse direction) |
| 3 | Combat (both sides fire, invaders die in one hit, the player has three lives) |

> Asking for invaders "based on the original game" works because Space Invaders is famous, and every current AI model has seen pictures of it during training. The same trick would not work for an obscure game.

### Exercise 6A. Add invaders, marching, and combat (20 min)

#### Prompt 1. Add the invaders

1. Click the `+` button at the **top** of the chat panel to start a **fresh chat session** [a new conversation with no memory of the earlier prompts; this keeps the context small and cheap]. Be careful: the `+` inside the chat input adds a file as context. The `+` at the top starts a new chat. Use the one at the top.
2. Above the chat input, click the `index.html` chip so it shows the `×` symbol. The file is now attached to your next prompt.
3. Switch the mode selector to **Plan**.
4. Paste this prompt and press Enter:

   ```
   Add invaders to this game. They should look like the invaders in the original Space Invaders arcade game, drawn in colour. Arrange them in five rows of eleven invaders each, near the top of the canvas. Do not add any movement or shooting yet. Just draw them in place.
   ```
5. Read the plan briefly. Switch the mode selector to **Agent**, press the **up arrow** key in the chat input to bring the prompt back, and press Enter.
6. Read the diff. Click **Keep** in the chat panel to accept all changes. Save the file with `Ctrl+S`.
7. The browser tab should auto-reload. You should see the player ship plus rows of coloured invaders at the top of the canvas.

> **If the invaders look wrong** (for example all the same shape, all white, or only one row): switch to Plan mode, describe what you actually see in plain English (such as *"All five rows look identical; please use the three different invader designs from the original game"*), and repeat steps 5 and 6. If you cannot fix it after two tries, see **Rescue 1. Sprites** in Appendix A.

#### Prompt 2. Make the invaders march

1. Check that `index.html` is still attached above the chat input (the chip should still show the `×`). If it is not, click the chip again to re-attach.
2. Switch the mode selector to **Plan** and send this prompt. The word **formation** [the group of invaders moving as one block] is the term the original arcade game uses, and Copilot will understand it:

   ```
   Now make the invaders march from side to side at a constant speed. When any invader in the formation reaches the left or right edge of the canvas, drop the whole formation down by one row and reverse the direction of travel. Do not add shooting yet.
   ```
3. Read the plan. Switch to **Agent**, press up arrow, press Enter. Read the diff, click **Keep**, save.
4. Test in the browser. The invaders should slide left, hit the left edge, drop down one row, slide right, hit the right edge, drop down again, and so on.

> **If the marching is jittery, too fast, or stops at the edge instead of bouncing**: see **Rescue 2. Stepped movement** in Appendix A.

#### Prompt 3. Add shooting and lives

1. Check that `index.html` is still attached.
2. Switch the mode selector to **Plan** and send this prompt. (A **bullet** [a small projectile that travels in a straight line] is what each side fires at the other.):

   ```
   Now add combat to the game. The player should fire a bullet upwards when I press the spacebar. The invaders should occasionally fire bullets downwards. A player bullet that hits an invader destroys that invader in one shot. An invader bullet that hits the player removes one life. The player starts with three lives. When all lives are gone, the game stops.
   ```
3. Read the plan. Switch to **Agent**, press up arrow, press Enter. This diff is the largest one so far. Scroll through the whole thing once before clicking **Keep**. Save the file.
4. Test in the browser. Click the page once to give it keyboard focus, then press the **spacebar** to fire. Invaders should fire back. Hits on both sides should register.

> **If shots pass through their targets, or lives do not deduct correctly**: see **Rescue 3. Collisions and game over** in Appendix A.

#### Things you may see along the way

- **Plan-mode follow-up questions.** Sometimes Plan mode replies with its own questions before producing the plan (for example: *"Should the player bullet be the same colour as the player?"*). Answer in plain English. If none of the offered options fit, pick "something else" and describe what you want.
- **Agent-mode approval prompts.** Agent mode may ask you to **approve** a specific action, such as writing to a file or running a command. This is a safety net so the AI does not silently do something you did not authorise. Read what it is asking, then click **Allow** if it matches what you wanted.
- **Auto going heavy or light.** Watch the model name above each response. A heavier model (such as Claude Sonnet or GPT-5) usually means Auto judged the prompt as needing more reasoning. If a prompt looks simple but Auto keeps going heavy, your prompt is probably vaguer than you think.

**Track each prompt**


| Prompt                  | Done? (yes / no) | Did you split it further? |
| ------------------------- | ------------------ | --------------------------- |
| 1. Add invaders (look)  |                  |                           |
| 2. Marching + edge-drop |                  |                           |
| 3. Combat + lives       |                  |                           |

**Checkpoint**


| Item                                             | Result |
| -------------------------------------------------- | -------- |
| Invaders are visible and in colour               |        |
| Invaders march sideways and drop at the edges    |        |
| Player can fire bullets by pressing the spacebar |        |
| **Bullets** destroy invaders in one hit          |        |
| Invaders fire back at the player                 |        |
| Player has three lives and loses one when hit    |        |

---

## Part 7. Mission C: polish (10 min)

### Exercise 7A. Choose one polish feature (10 min)

**Goal:** add one final piece to make the game feel finished. Pick **one** feature from the table below. Stop when it works. Do not chase a second feature in this part.


| Option                   | What it adds                                                                                                                                                                                        |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Score display**        | Counts how many invaders you have destroyed and shows the total at the top-left of the**canvas**.                                                                                                   |
| **Game-over screen**     | Shows a "GAME OVER" message and a Play Again button when the game ends, and lets you restart.                                                                                                       |
| **Sound effects**        | Plays short sounds when the player fires, when an invader is hit, and when the game ends. Uses the**Web Audio API** [a built-in browser tool for making sound in code, with no audio files needed]. |
| **Levels with speed-up** | When the player destroys every invader on screen, a fresh wave appears that moves faster than the last.                                                                                             |

#### Step-by-step

1. Click the `+` button at the **top** of the chat panel to start a fresh chat session.
2. Above the chat input, click the `index.html` chip so it shows the `×`.
3. Switch the mode selector to **Plan**.
4. Paste the prompt for the **one** feature you chose:

   **Score display:**

   ```
   Add a score that increases by 10 every time the player destroys an invader. Show the score in white pixel-style text at the top-left of the canvas.
   ```

   **Game-over screen:**

   ```
   When the player runs out of lives, or when any invader reaches the bottom of the canvas, stop the game and show a dark overlay with the text "GAME OVER" and a Play Again button in the middle. Pressing the button should reset the player, the invaders, the bullets, and the score, and restart the game.
   ```

   **Sound effects:**

   ```
   Add three short sound effects using the Web Audio API: a beep when the player fires, a small explosion noise when an invader is hit, and a longer descending tone when the game ends. Generate all sounds in code. Do not load any external audio files.
   ```

   **Levels with speed-up:**

   ```
   When the player destroys every invader on screen, spawn a fresh formation of invaders. Each new wave should move 20% faster than the previous one. Keep the player position, lives, and score the same between waves.
   ```
5. Read the plan. Switch to **Agent**, press up arrow, press Enter. Read the diff, click **Keep**, save.
6. Test in the browser. Play through the game until you can see your chosen feature in action.
7. Look at the model name above Copilot's response. Did Auto pick a light model or a heavy one?

> **Overriding Auto.** If Auto picked a light model and your feature is buggy after two tries, you may **override Auto** [manually pick a heavier model for one turn]. Click the model picker at the bottom of the chat input, choose a stronger model (such as Claude Sonnet 4.6 or GPT-5), send the prompt again, then switch back to Auto for everything else. Note the override in your Reflection at the end of this worksheet.

---

### SDL Mission D: Ask Copilot to publish your game on GitHub Pages

The whole lesson has been about directing Copilot Chat to do the programming work for you. Publishing your game on the public web is just another job you can hand to Copilot. In this SDL you will ask Copilot, in Agent mode, to commit your file, push it to a new GitHub repository, and turn on **GitHub Pages** [a free GitHub feature that serves the files in a repository as a real website]. You review and approve each step. You do not type any git commands yourself.

#### Concept: Copilot in the terminal

In Agent mode, Copilot Chat can do more than edit files. It can also run commands in the **integrated terminal** [the command-line panel built into VS Code, opened with ``Ctrl+` ``]. When Copilot wants to run a command, it shows you the command first and asks for your approval. This is the same Keep/Undo idea you used for diffs, applied to commands instead of code.

A few background terms you will see while Copilot works:

- **git** [a program that records every change to your files as commits, and lets you sync those commits with a server]
- **commit** [a saved snapshot of your files at one point in time]
- **push** [send your local commits up to GitHub]
- **repository** [a folder of files tracked by git, together with the full history of every commit]
- **branch** [a named version of your repository; you only have one branch in this SDL, called `main`]

#### Step-by-step

1. Open the integrated terminal in VS Code by pressing ``Ctrl+` `` (the backtick key, usually just below Escape). A terminal panel opens at the bottom of the editor.
2. In the terminal, type the command below and press Enter:

   ```
   git --version
   ```

   You should see a version number such as `git version 2.42.0`. If instead you see "command not found" or "is not recognized", install git from [git-scm.com](https://git-scm.com/downloads), restart VS Code, and try again before continuing.
3. Open the Copilot Chat panel. Click the `+` at the top to start a fresh chat session, then click the `index.html` chip above the chat input so it shows the `×` (now attached).
4. Switch the mode selector to **Agent**.
5. Paste this prompt and press Enter:

   ```
   I want to publish this single-file game to GitHub Pages so I can share the link with my class. Drive the whole process for me, running each command in the integrated terminal and waiting for my approval before moving on:

   1. Initialise git in this folder.
   2. Make a first commit with the message "Add Space Invaders game".
   3. Create a public GitHub repository called space-invaders-c240.
   4. Push the commit to the main branch.
   5. Enable GitHub Pages on the main branch.
   6. Tell me the live URL once Pages is ready.

   I am already signed in to GitHub through VS Code. If anything has to be done manually on github.com, tell me exactly what to click and I will come back when it is done.
   ```
6. Copilot will start proposing commands. For each one:

   a. Read the command Copilot shows in the terminal.

   b. Read the short explanation Copilot gives in the chat.

   c. Click **Allow** in the approval prompt, or **Deny** if anything looks wrong, and ask Copilot to explain or try a different approach.

   d. Watch the output appear in the terminal.
7. At some point Copilot may need an answer from you. For example, it may ask whether it should install the **GitHub CLI** [a program called `gh` that talks to GitHub from the terminal], or whether the repository should be public or private. Answer in plain English in the chat. Public is required for GitHub Pages on the free plan.
8. If Copilot says it cannot create the repository or enable Pages automatically, it will tell you the exact manual steps to take on github.com. Follow them, return to the chat, and type `Done, please continue.` so Copilot picks up where it left off.
9. When Copilot reports the live URL, open it in your browser. The game should load and be playable. Test the arrow keys, the spacebar, and whichever polish feature you added in Mission C.
10. Paste your live game link below so the lecturer can play it:

**My live game URL:** _(paste the GitHub Pages link here)_

> **What you just practised.** You did not have to memorise a single git command. You described the goal in plain English, Copilot worked out the right sequence of commands, ran them one by one with your approval, and adapted when something needed manual intervention. This is the same workflow real developers use for tasks they do rarely: outsource the syntax, review the actions, and pick up the underlying concepts as you go.

---

## Exit ticket

Before you leave today's session, complete the lesson **exit ticket** in MS Teams. The exit ticket is your in-class attendance marker. Submitting it is separate from posting your completed worksheet to Microsoft Teams; both are required.

---

## What we covered today


| Concept                        | One-line reminder                                                                                                      |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Copilot Chat**               | A chat panel inside VS Code, authenticated through your GitHub account, that can read your files and propose edits     |
| **Live Server**                | A small extension that serves your folder at`http://127.0.0.1:5500` and auto-reloads the browser on save               |
| **Slash commands** (`/`)       | `/clear`, `/explain`, `/fix`, `/tests`, `/new`. Quick single-purpose actions.                                          |
| **Chat participants** (`@`)    | `@vscode`, `@workspace`, `@newWorkspace`, `@terminal`, `@github`. Topic specialists.                                   |
| **File context**               | Attach the specific file via its chip or the`+` button. Cheaper and more accurate than `@workspace`                    |
| **Modes**                      | **Ask** answers, **Plan** outlines, **Agent** proposes a diff. Switch from the bottom-left of the chat input           |
| **Per-hunk vs Keep all**       | Per-hunk Keep / Undo in the editor cherry-picks parts of the diff. Keep in the chat panel accepts everything at once   |
| **Auto model selection**       | GitHub routes each turn to the cheapest model that can do the job. The model name is shown above each response         |
| **Premium-request budget**     | Copilot Student is metered (~300 premium requests per month). Clear prompts and fresh chat sessions stretch the budget |
| **The diff is non-negotiable** | The model is fast; you are the editor. Read every diff before accepting                                                |

---

## Reflection

Complete this section after finishing the activities. Submit this document to Microsoft Teams.

### What I already knew

Before today's session, what did you already know about AI coding assistants, for example from ChatGPT, Cursor, or Copilot's autocomplete?

Your answer:

---

### What I learned today

What is one thing from today's session that was new or surprising, either about how Copilot Chat works, or about the difference between Ask, Plan, and Agent?

Your answer:

---

### What I found difficult

Which part of the session was hardest to complete, and why?

Your answer:

---

### What I would use

Thinking about a real project or workplace scenario, which part of what you used today (the modes, attached file context, slash commands, or Auto model routing) would be most useful to apply? How specifically would you use it?

Your answer:

---

### Questions I still have

What is one thing from today's session you still do not fully understand?

Your answer:

---

## Submission

1. Save this worksheet with all tables and answers filled in.
2. Post this completed worksheet to the **Lesson 09 channel on Microsoft Teams**.

---

## Appendix A. Rescue Guide

Use this only if your game still looks or behaves differently from the demo. Before each rescue:

- Start a fresh Copilot chat with `+`
- Attach `index.html`
- Use **Plan** mode first, then **Agent**
- Test after every change

You can also ask Copilot to improve accuracy during planning, for example:

- "Make the invaders behave more like the original arcade game."
- "Match the movement and timing of the classic Space Invaders."
- "Make the sprites and gameplay closer to the arcade version."

Write your own prompt first. Use the checklist as guidance. Only use the **Last resort** prompt if your own attempt has failed twice.

### Rescue 1. Sprites

Your prompt should mention: original Space Invaders style **sprites** [the small pictures used for the player, the invaders, and the bullets], three different invader types, two **animation frames** [different pictures shown in sequence so something looks like it is moving] each, a proper player cannon **sprite**, **pixelated rendering** [a sharp, blocky look; the opposite of smooth, where each pixel is clearly visible].

**Last resort:** "Reference the original Space Invaders sprites online. Create three invader designs (squid, crab, and octopus), each with two animation frames. Replace the white player rectangle with a green cannon sprite. Add `image-rendering: pixelated` to the canvas CSS."

### Rescue 2. Stepped movement and speed-up

Your prompt should mention: **stepped movement** [the invaders jump a small distance at fixed intervals rather than sliding smoothly], not smooth scrolling, **formation** drops and reverses at edges, faster movement as invaders are destroyed, **animation frame** swap on each step.

**Last resort:** "Change invader movement to stepped motion with one move about every 500 ms. When the formation reaches an edge, drop it down and reverse direction. Speed up movement as invaders are destroyed. Swap animation frames on each step."

### Rescue 3. Collisions and game over

Your prompt should mention: smaller **hitboxes** [the invisible rectangles around each **sprite** that the game uses to check whether two things have collided], both **bullet** directions, losing lives, game-over conditions, overlay and final score, Play Again button, resetting all game state.

**Last resort:** "Shrink hitboxes to about 80% of sprite size. Player bullets should destroy invaders and award points. Invader bullets should remove a life and briefly flash the player. Trigger game over when lives reach zero or invaders reach the player row. Show a dark overlay with GAME OVER text, the final score, and a Play Again button with hover effects. Reset score, lives, invaders, and bullets when restarting."

### Rescue 4. Destructible bunkers

Your prompt should mention: four **bunkers** [the small shields between the player and the invaders that you can hide behind], pixel-art style, arched **bunker** shape, damage by small chunks (not full removal), damage from both **bullet** types.

**Last resort:** "Add four destructible pixel-art bunkers between the player and the invaders. Use an arched shield shape with a notch underneath. Damage should remove a small area around impact points. Both player and invader bullets should damage the bunkers."

### Rescue 5. HUD (heads-up display) polish

Your prompt should mention: pixel-style score display, lives shown as cannon icons, ground line, correct point values. (The HUD is the score, lives, and other information drawn on top of the game.)

**Last resort:** "Show the score in a pixel-style font at the top-left. Display remaining lives as small green cannon sprites at the bottom-left. Add a green ground line above the player. Use point values of 30 for squid, 20 for crab, and 10 for octopus."

If Auto gives weak results, switch the model manually for one rescue prompt, then switch back to Auto. Mention this in your reflection.

---

## Appendix B. Ollama fallback (only if Copilot is unavailable)

Use this appendix only if **any** of the following apply:

- You cannot get Copilot access through GitHub Education.
- You want to try Ollama's free cloud models.
- You have run out of your Copilot premium-request budget for the month.

**Note:** Not all Ollama models are free, and even free models have usage limits ([Ollama models](https://ollama.com/library)).

### Steps

1. Reinstall Ollama to get the latest version. Reinstalling is the supported upgrade path on Windows. Go to [ollama.com](https://ollama.com/), download the installer, and reinstall.
2. Open a **PowerShell terminal** [a text-based window where you type commands and read the program's reply, line by line]: press `Win + S`, type `powershell`, press Enter.
3. Confirm Ollama is installed:

   ```
   ollama --version
   ```
4. Launch Ollama's VS Code integration:

   ```
   ollama launch vscode
   ```
5. Select a model from the list, for example `gemma4:31b-cloud`. PowerShell will download the model **manifest** [a small file that describes which model files to fetch] and then VS Code will start.
6. In VS Code, open the Copilot Chat input. Click the **Auto** model picker, then click the **gear icon** in the top-right of the popup.
7. Confirm the model you selected appears under the **Ollama** provider in the Language Models list. Dismiss the window.
8. Back at the model picker, expand **Other Models** and select the Ollama model you installed.
9. The model picker should now show the Ollama model name (for example `gemma4:31b-cloud`) at the bottom of the chat input. Continue the lesson using that model instead of Auto.

> Ollama models do **not** count against your Copilot premium-request budget. They have their own provider-side limits.

---

*Save this file (`Ctrl+S`) and submit via Microsoft Teams when done.*
