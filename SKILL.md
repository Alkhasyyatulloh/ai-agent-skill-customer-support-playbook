---
name: ai-agent-skill-customer-support-playbook
description: Build a support playbook: tone rules, answer templates for common cases, and escalation paths.
---

# Customer Support Playbook (AI Agent Skill)

An independent skill for AI agent (framework-agnostic). This project is not official and is not endorsed by AI agent.

## Purpose

Build a support playbook: tone rules, answer templates for common cases, and escalation paths.

Use it when: Support replies are inconsistent and every hard case becomes a scramble.

It produces: A playbook with tone guide, 8-12 templates with placeholders, do/don't examples, and escalation rules.

## Inputs to gather

- Product or service description
- Most common customer questions
- Tone you want: formal, friendly, playful
- What agents may offer (refunds, replacements, credits)

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Set the tone

Three voice rules with example sentences that pass and fail.

### 2. Template the common cases

Each template: acknowledge, answer, next step, close; placeholders for names and numbers.

### 3. Handle the hard cases

Angry customer, broken promise, and 'I want a manager' flows that stay calm and honest.

### 4. Define escalation

What triggers escalation, to whom, and what information travels with the ticket.

### 5. Close the loop

How resolved cases feed back into the playbook and product fixes.

## Output format

A playbook with tone guide, 8-12 templates with placeholders, do/don't examples, and escalation rules.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A playbook with tone guide, 8-12 templates with placeholders, do/don't examples, and escalation rules.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Templates must never promise what the business will not deliver.
- No deceptive retention tricks, fake urgency, or hiding cancellation paths.
- Protect customer data: templates never ask for passwords or full card numbers.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Advanced (Tinggi) tier skill for AI agent (framework-agnostic). It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
