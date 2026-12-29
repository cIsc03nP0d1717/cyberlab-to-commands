# CyberLab-to-Commands

**An AI skill for cybersecurity lab walkthroughs, command explanations, and troubleshooting.**

## The problem

Cybersecurity and digital forensics lab instructions often mix long explanations, shell commands, application menus, and checkpoints. Switching between these instructions and a terminal can create unnecessary cognitive load. CyberLab-to-Commands organizes the work without removing the reasoning that students need to learn.

## What it does

- Converts lab text, screenshots, and terminal errors into ordered, copyable commands or clearly labeled actions.
- Explains the purpose and expected result of each actionable step.
- Preserves lab numbering, machine and shell context, and evidence-preservation requirements.
- Offers a complete walkthrough or an interactive mode that waits for verification before continuing.
- Troubleshoots errors and marks steps blocked by missing details instead of inventing values.

## How to use it

1. Download [`SKILL.md`](./SKILL.md).
2. Install or import it as a skill in an AI assistant that supports custom skills. Alternatively, attach the Markdown file as instructions in a compatible assistant.
3. Provide a lab instruction, screenshot, or terminal error from an authorized practice environment.
4. Choose **complete walkthrough** or **interactive mode**. In ChatGPT, an installed skill can be invoked by name.

Example prompt: `Use @cyberlab-to-commands to convert these lab instructions into a complete walkthrough.`

## Example: incomplete Linux lab instructions

**Input (original, synthetic practice lab):**

> Ubuntu lab VM, full walkthrough. Step 10: display the current working directory. Step 11: read the instructor-provided text file (its path is missing in my cropped notes). Step 12: count the lines in that file. Step 13: display the current username for documentation. Don't execute anything.

**Example output (from the revised skill's dry-run test):**

### Step 10 — Display the current working directory
**Where:** Ubuntu lab VM terminal.

```bash
pwd
```

**Purpose:** Identify the working directory.

**Expected result:** The absolute directory path.

### Step 11 — Read the instructor-provided text file

**Status:** Blocked until the instructor's file path is provided.

```bash
cat -- "/path/to/instructor-file.txt"
```

**Purpose:** Display the text file's contents.

**Expected result:** The contents appear in the terminal once the correct path is supplied.

### Step 12 — Count the lines in the file

**Status:** Blocked by the missing path.

```bash
wc -l -- "/path/to/instructor-file.txt"
```

**Purpose:** Count newline-terminated lines.

**Expected result:** The line count followed by the filename.

Replace the example path in Steps 11 and 12 with the actual instructor-provided path before running either command.

### Step 13 — Display the current username

```bash
whoami
```

**Purpose:** Document the effective user.

**Expected result:** The current effective username.

Steps 10 and 13 can be completed independently. The assistant asks for the missing file path and leaves Steps 11 and 12 pending. No commands were executed in this dry run.

## Testing and iteration

| Fresh test case | Observed behavior |
| --- | --- |
| Debian Python interpreter, interactive mode | Resumed at the current checkpoint and waited for confirmation. |
| Python syntax error | Explained the error, corrected the input, and asked for verification. |
| Windows PowerShell evidence-hash exercise | Preserved the working-copy path and flagged the missing reference hash. The initial output was not consistent about explicit purpose labels. |
| Ubuntu lab with a missing file path (after revision) | Preserved original numbering, flagged dependent steps, provided independent commands, and included purposes and expected results. |

After testing, the skill instructions were refined to require explicit purpose and expected-result labels, distinguish interpreter input from shell commands, and avoid blocking independent steps when a prerequisite is missing.

Tests evaluated generated guidance in simulated scenarios; they did not execute commands in a live CompTIA lab. A preliminary GitHub Copilot trial also correctly prompted for the walkthrough mode, but full cross-platform testing remains future work.

## Scope

This skill is intended for authorized educational, defensive security, and digital forensics practice. It provides guidance rather than executing commands or claiming unobserved success. The public examples are synthetic and contain no private lab materials or credentials.

## Project

Mission 1 — a reusable AI skill developed for a Handshake portfolio project by a cybersecurity student.
