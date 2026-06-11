# Prompt Engineering Strategy

This document outlines the prompt engineering architecture used to generate highly contextualized cover letters using the Google Gemini API.

## System Prompt Structure

The prompt is constructed programmatically to inject user state variables directly into the LLM context. It consists of three primary sections:

### 1. Persona & Instruction
This sets the LLM's role and primary objective.

```text
You are an expert career coach and professional copywriter. 
Write a highly compelling, professional, and personalized cover letter.
Do not include any placeholders like [Your Name] or [Date], just output the letter body directly as if it's ready to be sent.
```

### 2. Context Injection (State Variables)
Here, we inject the data captured from the frontend UI form.

```text
Here is the candidate's information:
- Name: {name}
- Target Role: {role}
- Target Company: {company}
- Key Skills: {skills}
```

### 3. Dynamic Personalization (Phase 3)
If the user uploads a resume PDF, the parsed text is appended to provide deep context.

```text
Additionally, incorporate the following experience extracted from the candidate's resume to make the letter highly contextualized:
--- RESUME TEXT ---
{resumeText}
-------------------
```

### 4. Constraints & Formatting
This ensures the output adheres to business logic (Markdown rendering, tone, length).

```text
Requirements:
1. Start with a strong hook expressing enthusiasm for the {role} position at {company}.
2. Highlight how the candidate's skills ({skills}) and background align with the company's needs.
3. Keep it concise, engaging, and professional (around 3-4 paragraphs).
4. Output the response in Markdown format. Ensure paragraphs are properly separated by blank lines.
5. Sign off with the candidate's name: {name}.
```

## Security Protocol
- The actual prompt injection happens purely on the client side just before transmission.
- The `VITE_GEMINI_API_KEY` is strictly managed via `.env` files and `import.meta.env`.
- It is never hardcoded or exposed in public repositories.
