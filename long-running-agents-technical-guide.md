# Effective Harnesses for Long-Running AI Agents: A Technical Guide

> **Version:** 1.0 | **Last Updated:** January 2026  
> **Source:** Anthropic Engineering Research & Claude Agent SDK Documentation

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [The Core Problem](#the-core-problem)
3. [The Two-Agent Pattern](#the-two-agent-pattern)
4. [Environment Architecture](#environment-architecture)
5. [Prompt Engineering](#prompt-engineering)
6. [Progress Tracking & State Management](#progress-tracking--state-management)
7. [Verification & Testing](#verification--testing)
8. [Context Management](#context-management)
9. [Security Considerations](#security-considerations)
10. [Implementation Reference](#implementation-reference)
11. [Troubleshooting](#troubleshooting)
12. [Future Directions](#future-directions)

---

## Executive Summary

Long-running AI agents face a fundamental challenge: they operate in discrete sessions with finite context windows, yet complex projects require work spanning hours or days. This guide presents Anthropic's research-backed solution using a **two-agent pattern** (initializer + coding agent) that enables consistent progress across multiple context windows.

**Key Outcomes:**
- Agents maintain goal-orientation across extended sessions
- Clean handoffs between context windows via structured artifacts
- Verified, incremental progress rather than one-shot attempts
- Production-quality outputs through systematic testing

---

## The Core Problem

### The Shift-Work Analogy

Imagine a software project staffed by engineers working in shifts, where each new engineer arrives with **no memory** of what happened on the previous shift. This is exactly the challenge long-running agents face:

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Session 1     │     │   Session 2     │     │   Session 3     │
│                 │     │                 │     │                 │
│  Fresh context  │────▶│  Fresh context  │────▶│  Fresh context  │
│  No memory      │     │  No memory      │     │  No memory      │
│                 │     │                 │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

### Why Compaction Isn't Sufficient

The Claude Agent SDK includes automatic **compaction**—summarizing previous messages when context limits approach. However, even with compaction enabled, frontier models like Claude Opus 4.5 fall short when given only high-level prompts.

**Observed Failure Modes:**

| Failure Mode | Description | Impact |
|--------------|-------------|--------|
| **One-Shotting** | Agent attempts entire project at once | Runs out of context mid-implementation; leaves features half-done and undocumented |
| **Premature Victory** | Agent sees partial progress and declares completion | Critical features remain unimplemented |
| **Broken Handoffs** | Next session inherits messy state | Time wasted debugging instead of progressing |
| **Incomplete Testing** | Features marked done without verification | Bugs compound across sessions |

---

## The Two-Agent Pattern

The solution decomposes the problem into two specialized agent roles, differentiated only by their initial user prompt:

### 1. Initializer Agent (First Session Only)

**Purpose:** Set up the foundation for all future coding agents.

**Responsibilities:**
- Read and understand the application specification
- Create comprehensive feature list with test cases
- Set up project structure and development environment
- Initialize git repository with descriptive commit
- Create environment setup script (`init.sh`)
- Begin initial progress notes

```
┌──────────────────────────────────────────────────────────────────┐
│                     INITIALIZER AGENT                            │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  INPUT:  app_spec.txt (high-level requirements)                  │
│                                                                  │
│  OUTPUTS:                                                        │
│  ├── feature_list.json   (200+ test cases, all "passes": false)  │
│  ├── init.sh             (environment setup script)              │
│  ├── claude-progress.txt (session handoff notes)                 │
│  ├── .git/               (initialized repository)                │
│  └── project structure   (directories per spec)                  │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 2. Coding Agent (All Subsequent Sessions)

**Purpose:** Make incremental progress and leave clean handoffs.

**Responsibilities:**
- Orient itself using filesystem artifacts
- Verify existing functionality before changes
- Work on ONE feature at a time
- Test thoroughly via actual UI (browser automation)
- Commit progress with descriptive messages
- Update progress notes for next session

```
┌──────────────────────────────────────────────────────────────────┐
│                       CODING AGENT                               │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  STARTUP SEQUENCE:                                               │
│  1. pwd                                                          │
│  2. ls -la                                                       │
│  3. cat app_spec.txt                                             │
│  4. cat feature_list.json | head -50                             │
│  5. cat claude-progress.txt                                      │
│  6. git log --oneline -20                                        │
│  7. Run init.sh / start dev server                               │
│  8. Verify existing features work                                │
│                                                                  │
│  WORK LOOP:                                                      │
│  ├── Pick highest-priority failing feature                       │
│  ├── Implement feature                                           │
│  ├── Test via browser automation (screenshots)                   │
│  ├── Only mark "passes": true after verification                 │
│  ├── git commit with descriptive message                         │
│  └── Update claude-progress.txt                                  │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## Environment Architecture

### Project Directory Structure

After initialization, your project should contain:

```
my_project/
├── app_spec.txt              # Original specification (copied)
├── feature_list.json         # Test cases - SOURCE OF TRUTH
├── init.sh                   # Environment setup script
├── claude-progress.txt       # Session handoff notes
├── .git/                     # Git repository
├── verification/             # Screenshots from testing
│   └── screenshots/
├── frontend/                 # App code (structure varies)
├── backend/
└── ...
```

### Critical Files Explained

#### `feature_list.json` — The Source of Truth

This JSON file contains all feature requirements as testable cases. Using JSON (not Markdown) reduces the likelihood of the model inappropriately modifying content.

**Schema:**

```json
{
  "features": [
    {
      "id": 1,
      "category": "functional",
      "priority": "high",
      "description": "User can create a new chat and receive AI response",
      "steps": [
        "Navigate to main interface",
        "Click 'New Chat' button",
        "Type a message in the input field",
        "Press Enter or click Send",
        "Verify AI response appears in chat window"
      ],
      "passes": false
    },
    {
      "id": 2,
      "category": "functional",
      "priority": "high",
      "description": "Chat history persists in sidebar",
      "steps": [
        "Create a new conversation",
        "Send at least one message",
        "Verify conversation appears in sidebar",
        "Refresh the page",
        "Verify conversation still appears"
      ],
      "passes": false
    }
  ]
}
```

**Critical Rules:**
- Agent may ONLY change the `"passes"` field
- Never remove or edit test descriptions
- Use strongly-worded instructions: *"It is unacceptable to remove or edit tests because this could lead to missing or buggy functionality"*

#### `claude-progress.txt` — Session Handoff Notes

Free-form text file documenting what each session accomplished:

```
=== Session 1 (2026-01-05) ===
Initializer agent session.
- Created feature_list.json with 203 test cases
- Set up Next.js frontend + FastAPI backend structure
- Created init.sh for environment setup
- Initial commit with project scaffolding

=== Session 2 (2026-01-05) ===
- Implemented basic chat UI (features #1-3)
- Backend API endpoint for /chat working
- Fixed CORS configuration
- Screenshots in verification/session2/
- Commit: "feat: basic chat functionality"

=== Session 3 (2026-01-05) ===
- Working on conversation persistence (#4-6)
- ISSUE: SQLite locking under concurrent requests
- TODO: Consider switching to PostgreSQL
- Partial progress - did not mark any features as passing
```

#### `init.sh` — Environment Setup Script

Enables any session to quickly bootstrap the development environment:

```bash
#!/bin/bash

# init.sh - Environment setup for development

echo "Setting up development environment..."

# Backend setup
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
echo "Starting backend server on port 8000..."
uvicorn main:app --reload --port 8000 &
BACKEND_PID=$!

# Frontend setup  
cd ../frontend
npm install
echo "Starting frontend server on port 3000..."
npm run dev &
FRONTEND_PID=$!

echo "Development servers started:"
echo "  Frontend: http://localhost:3000"
echo "  Backend:  http://localhost:8000"
echo ""
echo "PIDs: Frontend=$FRONTEND_PID, Backend=$BACKEND_PID"
```

---

## Prompt Engineering

### Initializer Prompt Template

```markdown
# Initializer Agent Prompt

You are the FIRST agent in a long-running autonomous development process. 
Your job is to set up the foundation for all future coding agents.

## Step 1: Read the Specification
Start by reading `app_spec.txt` in your working directory. This file contains 
the complete specification for what you need to build. Read it carefully 
before proceeding.

## Step 2: Create Feature List
Based on app_spec.txt, create a file called `feature_list.json` with 200 
detailed end-to-end test cases. This file is the single source of truth 
for what needs to be built.

Each feature should include:
- Unique ID
- Category (functional, ui, performance, security)
- Priority (high, medium, low)
- Clear description
- Step-by-step testing procedure
- "passes": false (initial state)

**CRITICAL:** It is unacceptable to remove or edit tests once created. 
Future agents may only change the "passes" field.

## Step 3: Create Environment Script
Create `init.sh` that future agents can use to quickly set up and run the 
development environment. Base this on the technology stack in app_spec.txt.

## Step 4: Initialize Git Repository
```bash
git init
git add .
git commit -m "Initial project setup

- feature_list.json with 200+ test cases
- Project structure per specification
- init.sh for environment setup"
```

## Step 5: Create Progress File
Create `claude-progress.txt` and document what you accomplished in this session.

## Important Notes
- The next agent will continue from here with a FRESH context window
- You have unlimited time across many sessions
- Focus on quality over speed
- Leave the environment in a clean, well-documented state
```

### Coding Agent Prompt Template

```markdown
# Coding Agent Prompt

You are continuing work on a long-running autonomous development task. 
This is a FRESH context window - you have no memory of previous sessions.

## Step 1: Get Your Bearings

Run these commands to understand the current state:

```bash
# 1. See your working directory
pwd

# 2. List files to understand project structure
ls -la

# 3. Read the project specification
cat app_spec.txt

# 4. Read the feature list to see all work
cat feature_list.json | head -100

# 5. Read progress notes from previous sessions
cat claude-progress.txt

# 6. Check recent git history
git log --oneline -20

# 7. Count remaining tests
cat feature_list.json | grep '"passes": false' | wc -l
```

Understanding app_spec.txt is CRITICAL - it contains full requirements.

## Step 2: Start the Development Environment

Run `init.sh` if it exists. Otherwise, start servers manually and document 
the process in init.sh for future sessions.

## Step 3: Verify Existing Functionality

**The previous session may have introduced bugs.** Before implementing 
anything new, you MUST run verification tests on core functionality.

Use browser automation to:
1. Navigate to the application
2. Test fundamental features that should already work
3. If anything is broken, fix it FIRST before new work

## Step 4: Implement ONE Feature

Look at feature_list.json and find the highest-priority feature with 
`"passes": false`. 

**Focus on completing ONE feature perfectly** before moving on. It's okay 
if you only complete one feature in this session.

## Step 5: Test Like a Human User

**CRITICAL:** You MUST verify features through the actual UI.

- Use browser automation (Puppeteer/Playwright)
- Take screenshots as evidence
- Test with mouse and keyboard interactions
- Do NOT take shortcuts with JavaScript evaluation
- Do NOT use developer console workarounds

## Step 6: Update Feature Status

**ONLY change "passes" field AFTER verification with screenshots.**

Never mark a feature as passing based on:
- Code inspection alone
- Unit tests alone
- curl commands alone
- Console output alone

## Step 7: Commit Your Progress

```bash
git add .
git commit -m "Implement [feature name] - verified end-to-end

- Added [specific changes]
- Tested with browser automation
- Updated feature_list.json: marked test #X as passing
- Screenshots in verification/ directory"
```

## Step 8: Update Progress Notes

Before ending your session, append to claude-progress.txt:
- What you accomplished
- Any issues encountered
- Suggestions for next session
- Current state of the application

## Your Goal
Production-quality application with all tests passing.

## Remember
- You have unlimited time across many sessions
- Quality over speed
- One feature at a time
- Always leave a clean handoff
```

---

## Progress Tracking & State Management

### Git as Primary State Machine

Git serves multiple critical functions:

1. **State Recovery:** Revert bad changes to known-good states
2. **Progress Visibility:** `git log` shows exactly what was done
3. **Audit Trail:** Every change is documented
4. **Handoff Context:** Commit messages explain intent

**Commit Message Template:**

```
<type>: <short description>

- <bullet point of specific change>
- <bullet point of specific change>
- Updated feature_list.json: marked test(s) #X as passing
- Verified via: <verification method>

[Optional: Known issues or notes for next session]
```

**Type Prefixes:**
- `feat:` New feature implementation
- `fix:` Bug fix
- `refactor:` Code restructuring without behavior change
- `test:` Test-related changes
- `docs:` Documentation updates
- `chore:` Maintenance tasks

### Session Startup Checklist

Every coding agent session should begin with:

```bash
# 1. Confirm working directory
pwd

# 2. Check project structure
ls -la

# 3. Review specification (refresh understanding)
cat app_spec.txt

# 4. Check feature progress
cat feature_list.json | jq '.features | map(select(.passes == true)) | length'
# Output: number of passing features

cat feature_list.json | jq '.features | map(select(.passes == false)) | length'  
# Output: number of remaining features

# 5. Read handoff notes
cat claude-progress.txt

# 6. Review recent commits
git log --oneline -20

# 7. Check for uncommitted changes
git status

# 8. Start dev environment
./init.sh

# 9. Run smoke test on existing functionality
# (use browser automation)
```

---

## Verification & Testing

### The Testing Problem

Without explicit prompting, Claude tends to:
- ✅ Make code changes
- ✅ Write unit tests
- ✅ Run `curl` commands against dev server
- ❌ Actually verify end-to-end functionality

### Browser Automation Solution

Providing browser automation tools (Puppeteer MCP, Playwright) dramatically improves verification quality:

```javascript
// Example: Puppeteer verification script
const puppeteer = require('puppeteer');

async function verifyNewChatFeature() {
  const browser = await puppeteer.launch({ headless: false });
  const page = await browser.newPage();
  
  // Navigate to app
  await page.goto('http://localhost:3000');
  await page.screenshot({ path: 'verification/01-initial-load.png' });
  
  // Click new chat button
  await page.click('[data-testid="new-chat-button"]');
  await page.screenshot({ path: 'verification/02-new-chat-clicked.png' });
  
  // Type message
  await page.type('[data-testid="chat-input"]', 'Hello, Claude!');
  await page.screenshot({ path: 'verification/03-message-typed.png' });
  
  // Send message
  await page.click('[data-testid="send-button"]');
  
  // Wait for response
  await page.waitForSelector('[data-testid="assistant-message"]', { 
    timeout: 30000 
  });
  await page.screenshot({ path: 'verification/04-response-received.png' });
  
  // Verify response exists
  const response = await page.$eval(
    '[data-testid="assistant-message"]', 
    el => el.textContent
  );
  
  if (response && response.length > 0) {
    console.log('✅ Feature verified: New chat with AI response');
    return true;
  }
  
  console.log('❌ Feature failed: No response received');
  return false;
}
```

### Verification Rules

**DO:**
- Test through actual UI with browser automation
- Take screenshots as evidence
- Use mouse clicks and keyboard input
- Wait for UI state changes
- Store screenshots in `verification/` directory

**DON'T:**
- Mark features passing based on code inspection
- Use `page.evaluate()` to bypass UI
- Trust unit test results alone
- Skip visual verification
- Use API calls instead of UI testing

### Known Limitations

Some bugs remain difficult to catch:
- Browser-native alert modals (not visible through Puppeteer)
- CSS rendering issues
- Timing-sensitive interactions
- Mobile-specific behaviors

Document these limitations in progress notes when encountered.

---

## Context Management

### Claude Agent SDK Context Features

The Claude Agent SDK provides several context management capabilities:

#### 1. Automatic Compaction

When context limits approach, the SDK automatically summarizes previous messages:

```python
from claude_code_sdk import query, ClaudeCodeOptions

options = ClaudeCodeOptions(
    # Context compaction happens automatically
    # No explicit configuration needed
)

async for message in query(prompt="Continue the implementation", options=options):
    print(message)
```

#### 2. Context Editing (Beta)

For Claude Sonnet 4.5+, context editing automatically clears older tool calls:

```python
response = client.beta.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=4096,
    messages=[...],
    betas=["context-management-2025-06-27"],
    context_management={
        "edits": [
            {
                "type": "clear_tool_uses_20250919",
                "trigger": {"type": "input_tokens", "value": 150000},
                "keep": {"type": "tool_uses", "value": 5},
                "clear_at_least": {"type": "input_tokens", "value": 50000}
            }
        ]
    },
    tools=[...]
)
```

#### 3. Memory Tool (Beta)

Store and retrieve information outside the context window:

```python
response = client.beta.messages.create(
    model="claude-sonnet-4-5",
    messages=[...],
    tools=[
        {
            "type": "memory_20250818",
            "name": "memory"
        }
    ],
    betas=["context-management-2025-06-27"]
)
```

### Multi-Context Window Best Practices

From the Claude 4 Prompting Guide:

#### Starting Fresh vs Compacting

> When a context window is cleared, consider starting with a brand new context window rather than using compaction. Claude 4.5 models are extremely effective at discovering state from the local filesystem.

#### Be Prescriptive About Startup

Include explicit instructions:
- *"Call pwd; you can only read and write files in this directory."*
- *"Review progress.txt, tests.json, and the git logs."*
- *"Manually run through a fundamental integration test before moving on to implementing new features."*

#### Encourage Complete Context Usage

```markdown
You have a large context window. Use it efficiently:
- Complete components fully before moving on
- Don't start new features until current work is committed
- Prefer finishing one feature over partial progress on multiple
```

### Context Awareness

Claude Sonnet 4.5 and Haiku 4.5 feature **context awareness**—the model tracks its remaining token budget throughout conversations. Leverage this by:

```markdown
If you are running low on context:
1. Commit all current progress
2. Update claude-progress.txt thoroughly  
3. Document any incomplete work
4. The next session will continue from here
```

---

## Security Considerations

### Bash Command Allowlisting

Implement a security layer to restrict what commands agents can execute:

```python
# security.py

ALLOWED_COMMANDS = {
    # Navigation
    'pwd', 'cd', 'ls', 'find', 'tree',
    
    # File operations (read)
    'cat', 'head', 'tail', 'less', 'grep', 'wc',
    
    # File operations (write)
    'touch', 'mkdir', 'cp', 'mv',
    
    # Git
    'git',
    
    # Development
    'npm', 'node', 'python', 'pip', 'uvicorn',
    'curl', 'wget',
    
    # Process management
    'kill', 'ps', 'lsof',
}

BLOCKED_PATTERNS = [
    'rm -rf',
    'sudo',
    '> /dev',
    'chmod 777',
    'eval',
    'exec',
]

def validate_command(command: str) -> bool:
    """
    Validate a bash command against security rules.
    Returns True if allowed, False if blocked.
    """
    # Check for blocked patterns
    for pattern in BLOCKED_PATTERNS:
        if pattern in command:
            return False
    
    # Extract base command
    parts = command.strip().split()
    if not parts:
        return False
    
    base_cmd = parts[0]
    
    # Allow if in allowlist
    return base_cmd in ALLOWED_COMMANDS
```

### Implementing Security Hooks

In the Claude Agent SDK, use pre-tool hooks to intercept commands:

```python
from claude_code_sdk import ClaudeCodeOptions

def security_hook(tool_name: str, tool_input: dict) -> bool:
    """
    Pre-tool hook for security validation.
    Return True to allow, False to block.
    """
    if tool_name == "bash":
        command = tool_input.get("command", "")
        if not validate_command(command):
            print(f"BLOCKED: {command}")
            return False
    return True

options = ClaudeCodeOptions(
    pre_tool_hook=security_hook,
    permission_mode="manual",  # Require confirmation for sensitive ops
    allowed_tools=["Read", "Write", "Bash", "Grep"],
)
```

### Permission Modes

| Mode | Description | Use Case |
|------|-------------|----------|
| `acceptAll` | All tool calls auto-approved | Development/trusted environments |
| `acceptEdits` | File edits auto-approved, others require confirmation | Supervised development |
| `manual` | All tool calls require confirmation | Production/sensitive operations |

---

## Implementation Reference

### Repository Structure

```
autonomous-coding/
├── autonomous_agent_demo.py  # Main entry point
├── agent.py                  # Agent session logic
├── client.py                 # Claude SDK client configuration
├── security.py               # Bash command allowlist
├── progress.py               # Progress tracking utilities
├── prompts.py                # Prompt loading utilities
├── prompts/
│   ├── app_spec.txt          # Application specification
│   ├── initializer_prompt.md # First session prompt
│   └── coding_prompt.md      # Continuation session prompt
└── requirements.txt          # Python dependencies
```

### Minimal Implementation

```python
# autonomous_agent_demo.py

import asyncio
from pathlib import Path
from claude_code_sdk import query, ClaudeCodeOptions

async def run_session(project_dir: Path, is_first_session: bool):
    """Run a single agent session."""
    
    # Load appropriate prompt
    prompt_file = "initializer_prompt.md" if is_first_session else "coding_prompt.md"
    prompt = (project_dir / "prompts" / prompt_file).read_text()
    
    # Configure options
    options = ClaudeCodeOptions(
        cwd=str(project_dir),
        permission_mode="acceptEdits",
        allowed_tools=["Read", "Write", "Bash", "Grep", "Glob"],
    )
    
    # Run agent
    async for message in query(prompt=prompt, options=options):
        if hasattr(message, 'content'):
            for block in message.content:
                if block.type == "text":
                    print(block.text)
                elif block.type == "tool_use":
                    print(f"[Tool: {block.tool_name}]")

def main():
    project_dir = Path("./my_project")
    project_dir.mkdir(exist_ok=True)
    
    # Check if this is first session
    is_first_session = not (project_dir / "feature_list.json").exists()
    
    # Run session
    asyncio.run(run_session(project_dir, is_first_session))

if __name__ == "__main__":
    main()
```

### Running Multiple Sessions

```bash
# First session (initialization)
python autonomous_agent_demo.py
# Agent creates feature_list.json, init.sh, etc.

# Subsequent sessions (coding)
python autonomous_agent_demo.py
# Agent picks up where previous session left off

# Monitor progress
watch -n 5 'cat my_project/feature_list.json | jq ".features | map(select(.passes == true)) | length"'
```

---

## Troubleshooting

### Common Issues and Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| "Command blocked by security hook" | Command not in allowlist | Add to `ALLOWED_COMMANDS` in `security.py` |
| Agent declares victory early | Missing feature tracking | Ensure `feature_list.json` exists with clear pass/fail states |
| Session hangs on first run | Generating 200 test cases takes time | This is normal; watch for `[Tool: ...]` output |
| Features marked passing incorrectly | Insufficient verification | Strengthen verification prompts; require screenshots |
| Context exhausted mid-feature | Feature too complex | Break into smaller sub-features |
| "API key not set" | Missing environment variable | `export ANTHROPIC_API_KEY=your_key` |

### Debugging Commands

```bash
# Check feature progress
cat feature_list.json | jq '.features | group_by(.passes) | map({passes: .[0].passes, count: length})'

# View recent activity
git log --oneline -10
tail -50 claude-progress.txt

# Check for uncommitted changes
git status
git diff

# Verify servers running
lsof -i :3000  # Frontend
lsof -i :8000  # Backend
```

---

## Future Directions

### Open Questions

1. **Single Agent vs Multi-Agent Architecture**
   
   Would specialized agents (testing agent, QA agent, code cleanup agent) outperform a single general-purpose coding agent?

2. **Domain Generalization**
   
   This guide focuses on full-stack web development. How do these patterns apply to:
   - Scientific research workflows
   - Financial modeling
   - Document processing
   - Data pipeline development

3. **Verification Improvements**
   
   Current limitations include:
   - Browser-native modals not visible
   - CSS rendering verification
   - Mobile/responsive testing
   - Performance regression detection

### Emerging Capabilities

As of January 2026, new features to watch:

- **1M Token Context Window** (Beta): Available for Claude Sonnet 4.5
- **Context Editing API**: Automatic tool call clearing
- **Memory Tool**: Persistent storage outside context window
- **Tool Search Tool**: Dynamic tool discovery for large tool libraries
- **Subagent Resume**: Continue subagent conversations across sessions

---

## References

- [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) — Anthropic Engineering
- [Building Agents with the Claude Agent SDK](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk) — Anthropic Engineering
- [Claude Agent SDK Documentation](https://platform.claude.com/docs/en/agent-sdk/overview) — Claude Developer Platform
- [Claude 4 Prompting Best Practices](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices) — Claude Docs
- [Context Windows Documentation](https://docs.claude.com/en/docs/build-with-claude/context-windows) — Claude Docs
- [Context Editing Documentation](https://docs.claude.com/en/docs/build-with-claude/context-editing) — Claude Docs
- [Autonomous Coding Quickstart](https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding) — GitHub

---

## Appendix: Quick Reference Card

```
┌────────────────────────────────────────────────────────────────────┐
│                 LONG-RUNNING AGENT CHECKLIST                       │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  INITIALIZATION (First Session)                                    │
│  □ Read app_spec.txt thoroughly                                    │
│  □ Create feature_list.json (200+ cases, all passes: false)        │
│  □ Create init.sh (environment setup)                              │
│  □ Initialize git repository                                       │
│  □ Create claude-progress.txt                                      │
│  □ Commit all artifacts                                            │
│                                                                    │
│  SESSION START (Every Session)                                     │
│  □ pwd, ls -la                                                     │
│  □ Read app_spec.txt                                               │
│  □ Read feature_list.json                                          │
│  □ Read claude-progress.txt                                        │
│  □ git log --oneline -20                                           │
│  □ Run init.sh                                                     │
│  □ Verify existing features work                                   │
│                                                                    │
│  DURING SESSION                                                    │
│  □ Work on ONE feature at a time                                   │
│  □ Test via browser automation                                     │
│  □ Take screenshots as evidence                                    │
│  □ Only mark passes: true after verification                       │
│  □ Commit with descriptive messages                                │
│                                                                    │
│  SESSION END                                                       │
│  □ All progress committed                                          │
│  □ claude-progress.txt updated                                     │
│  □ No uncommitted changes (git status clean)                       │
│  □ Feature status accurately reflects reality                      │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

*This guide is based on Anthropic's published research and documentation as of January 2026. For the latest updates, consult the official Claude documentation.*
