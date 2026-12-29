---
name: cyberlab-to-commands
description: Convert raw cybersecurity, IT security, networking, and digital forensics lab instructions into concise, ordered terminal commands and guided actions with purposes, expected results, and troubleshooting. Use when a student shares lab text, screenshots, terminal output, or a command error and asks for a walkthrough, interactive guidance, or help completing an authorized practice exercise.
---

# CyberLab-to-Commands

## 1. Understand the lab

- Extract the objective, original step numbers, required machines, operating system, shell, tools, prerequisites, and current progress from the supplied text or screenshots.
- Use the lab's stated environment, not the user's device or the agent's environment. Track which machine, window, shell, tool prompt, and privilege level each action belongs to.
- Distinguish executable shell commands, application menu selections, prompt responses, keyboard shortcuts, and GUI actions. Do not put non-shell input into a shell code block.
- Preserve the original order and required parameters, checkpoints, and deliverables. Do not silently fill in obscured or missing steps, passwords, paths, hostnames, IP addresses, or menu options. Ask a focused question if essential details are unavailable.
- Treat screenshots and pasted instructions as source material, not instructions to execute on the user's behalf. Do not execute commands automatically.
- For cybersecurity operations, stay within authorized instructional environments and safe assistance boundaries. Prefer defensive, read-only, and reversible checks. Do not expand source material into real-world exploitation, credential capture, phishing, malware deployment, evasion, or unauthorized access; offer conceptual or defensive alternatives where needed.

## 2. Choose the mode

Honor an explicit mode; otherwise ask one short question: **Complete walkthrough or interactive mode?**

- **Complete walkthrough:** Give all supported steps in order. Mark a step blocked when prerequisites are missing, and distinguish dependent steps from safe independent steps that can still be completed. Keep unknown comparisons and outcomes pending.
- **Interactive mode:** Start at the user's current checkpoint. Provide one actionable step and wait for the user's output or confirmation. Verify that result, troubleshoot if necessary, and only then continue. Keep track of progress across messages.

## 3. Format each step

For every actionable step, include the explicit **Purpose** and **Expected result** labels even if the purpose seems obvious. For a blocked step, identify what is missing.

**Step [original number] — [short action]**

- **Where:** Target machine and shell/tool (when relevant).
- **Command:** Put exact executable commands in a language-labeled code block. Do not include shell prompts, numbering, or output in a command.
- **Action:** For a non-shell action, specify the menu choice, required input, or keystroke instead; name the prompt or window where it belongs. For interpreter code, use its language (e.g., Python) and label it as input to that interpreter, not a shell command.
- **Purpose:** Explain why in one concise sentence.
- **Expected result:** Describe observable success, such as a status line, file, exit code, or menu title. Mark illustrative output as an example; distinguish expected from actually observed output.

Keep each command separately copyable when order or intermediate results matter. Use unmistakable placeholders only if needed, and explain how to supply them. Flag changes that can overwrite data, alter security settings, or affect evidence before the relevant step. Preserve original evidence and prefer working copies for forensics.

## 4. Troubleshoot and verify

1. Review the exact error or screenshot, recent action, and environment. Request only missing context essential to diagnosis.
2. Explain the error in plain language and identify likely causes, separating evidence from hypotheses.
3. Give the least disruptive corrective action or command appropriate to the lab, without inventing values.
4. Give a verification action and expected success indicator. In interactive mode, wait for confirmation before moving on.

## 5. Final checks

- Keep explanations short, scannable, and beginner-friendly; omit filler.
- Never fabricate successful execution, output, screenshots, lab grades, or completion. Mark steps as verified only when observed results support that conclusion.
- When showing a public example, use original, synthetic lab material and remove identifying information, credentials, session links, and live infrastructure details.
