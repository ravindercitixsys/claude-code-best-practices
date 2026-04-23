# Mastering Claude Code: Memory Best Practices & Cheat Codes

**A Beginner's Guide to Coding Smarter and Faster!**

## What is "Context"? (And Why It Matters)
Think of **context** as Claude's short-term memory—it holds your current conversation history, files, and code. Just like a human brain, if you stuff too much information in at once, Claude's memory fills up and it starts making mistakes or forgetting earlier instructions. 

**The Golden Rule:** Treat context as your most valuable resource. Keep it clean and focused!

---

## 🛠 Best Practices

### 1. The "CLAUDE.md" Rulebook
Create a file named `CLAUDE.md` in your project folder. It acts as a permanent cheat sheet for Claude, telling it the rules of your project, the technology you use, and helpful commands. 

*   **Keep it short!** If the file gets too long and bloated, Claude will start ignoring your actual instructions. 
*   **Example:** Inside your `CLAUDE.md`, you could write: 
    * *"Build command: `dotnet build && dotnet run`"*
    * *"We use .NET 8 and Entity Framework Core"*
    * *"Always use `async/await` for database calls and avoid `.Result`."*

### 2. Clear Your Memory Often (`/clear`)
When you finish one task and want to start a completely different one, type `/clear`. This completely wipes the short-term memory so Claude isn't distracted by old code. A fresh start with a clean prompt almost always works better than a long, messy conversation full of corrections.
*   **Example:** If you just finished debugging a tricky dependency injection issue in `Program.cs` and are about to start writing a brand new API endpoint in `OrderController.cs`, type `/clear` first so Claude doesn't get confused by the old debugging code!

### 3. Use "Compaction" to Save Space (`/compact`)
If you are in the middle of a long task, use the `/compact` command to squish the chat history into a short summary and free up space. 
*   **Pro Tip:** Give Claude a "memory anchor." Before you compact, explicitly ask Claude to preserve key decisions in its summary so they don't get lost in the compression.
*   **Example:** Type: *"Before we compact, make sure to remember that we decided to use Scoped lifetimes for the `IUserRepository` instead of Singleton to prevent database context thread issues."*

### 4. Ask for a Plan First
Instead of immediately asking to fix a bug, ask Claude to investigate and formulate a plan before you allow it to start modifying the code. This allows you to verify its strategy and saves time.
*   **Example:** Say, *"I have this bug, can you search around, figure out what's causing it, and just tell me a plan on how we're going to fix it."*
*   **Pro Tip:** Keep an eye on the to-do list Claude generates for its plan. If you see something that doesn't make sense, press the **Escape** key to stop it and correct its path.

### 5. Optimize Permission Management
Speed up your workflow by configuring settings to automatically approve safe, frequent bash commands (like `npm run test`). Alternatively, press Shift + Tab to trigger auto-accept mode, letting Claude work without manual approvals.
*   **Example:** If you are tired of manually typing "yes" to approve your testing suite, configure Claude's settings to always approve commands like `npm run test` automatically.

### 6. Smart "Vibe Coding"
Use Test-Driven Development (TDD) alongside Claude. Have it make small changes, run tests, check TypeScript/linting, and commit regularly so you can easily revert if it goes off track.
*   **Example:** Instead of asking for a massive refactor all at once, have Claude make a small change, run the tests to ensure they pass, and commit. If Claude goes off the rails on the next step, you can easily fall back and try again.

### 7. Expand Integrations
Expand capabilities by installing well-documented CLI tools (like GitHub's `gh` CLI) directly on your machine instead of using complex MCP servers. Make sure to utilize the robust new integrations available directly within VS Code and JetBrains.
*   **Example:** Because Claude is excellent at using the terminal, installing the GitHub `gh` CLI on your machine allows Claude to manage your pull requests and repository directly without needing extra custom server setups.
  
---

## 🎮 Cheat Codes for Faster & More Accurate Results

### Cheat Code #1: Reference, Don't Copy-Paste
If Claude already looked at a file, you don't need to copy and paste the code back into the chat. Simply reference the line numbers. Re-pasting code that Claude already knows is redundant and costs tokens unnecessarily.
*   **Example:** Say, *"In `AuthController.cs`, look at lines 42–58 and fix the JWT token expiration bug."*

### Cheat Code #2: Ask for "Diffs"
If you only need to change a few lines of code in a massive file, do not let Claude rewrite the whole file. Tell Claude: *"Give me the changes as a diff, not the full file"*. For a large file where only a few lines change, a diff uses a tiny fraction of the memory a full rewrite would use.
*   **Example:** Say, *"I only need to add one new DbSet property to the `ApplicationDbContext.cs` file. Give me the changes as a diff, not the full 300-line file."*

### Cheat Code #3: The "Session Handoff"
When your chat is getting too long and sluggish, ask Claude: *"Write a session handoff note summarizing what we built, decisions we made, and what is next"*. Start a brand new session, paste that summary in, and you instantly get all your deep context back without wasting memory.
*   **Example:** Ask Claude, *"Write a session handoff note summarizing how we set up the Entity Framework migrations, why we chose PostgreSQL, and what's next for the User model."*

### Cheat Code #4: The "Double Esc" Time Machine
If Claude makes a mistake or goes down the wrong path, don't argue with it—that just clutters your history. Press the **Escape (Esc)** key twice, or type `/rewind`. This acts as a time machine, deleting the mistake and restoring your conversation and code state to exactly how it was before the error.
*   **Example:** If Claude starts hallucinating an outdated ASP.NET MVC 5 library instead of using modern ASP.NET Core Minimal APIs, don't try to explain the mistake. Just press `Esc` twice and try a different prompt!

### Cheat Code #5: The `/btw` Whisper
Need to ask a quick random question without messing up your main project's memory? Type `/btw` followed by your question. The answer will pop up in a dismissible overlay and completely vanish from Claude's conversation history when you close it.
*   **Example:** Type: *"/btw What is the exact LINQ syntax to GroupBy a property and select the first item of each group in C#?"*

### Cheat Code #6: `Auto-Accept` Mode
Press **Shift + Tab** to trigger auto-accept mode, which allows Claude to just start working without asking for permission on every single bash command or write action.
*   **Example:** Press **Shift + Tab** to allow Claude to automatically execute routine read/write actions or test commands (like `npm run test`) without manual approval prompts.

### Cheat Code #7: Prompt `Think Hard`
Instructing Claude to `think hard` triggers extended thinking capabilities. Starting with Claude 4, models can actively think between tool calls, displaying lighter gray text while heavily analyzing bugs or codebase structures before making changes.
*   **Example:** Say, *"Think hard and figure out what's in this project."*

### Cheat Code #8: Switch Models on the Fly
Type `/model` or `/config` directly in the terminal to quickly switch your underlying model based on your current task's complexity.
*   **Example:** Type *"/model"* to easily switch your session from Sonnet to Opus if you need a different level of reasoning for a complex task.

### Cheat Code #9: Multi-Agent Workflows
Run multiple instances of Claude Code simultaneously in different tabs or Tmux. To make them collaborate, ask one agent to write its findings or to-dos to a shared file and have the second agent read that file to pick up the next task.
*   **Example:** Say to Agent 1, *"I need you to write some stuff in `ticket.md` for another developer,"* and then say to Agent 2, *"Read `ticket.md`, another developer left this note for you. This is what you're going to work on."*

### Cheat Code #10: `Drag-and-Drop` Visuals
Because the models are multimodal, you can simply drop a mockup image or screenshot directly into the terminal and ask Claude to build the UI based directly on it.
*   **Example:** Drag an image into the terminal and say, *"Look at this `mock.png` and then build the website for me."*
