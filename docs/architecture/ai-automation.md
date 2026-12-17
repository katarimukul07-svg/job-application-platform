# AI and automation

Provider-neutral interface: generate(task, verified_inputs, policy_context, output_schema, budget). Return structured output, provider/model version, prompt version, citations to supplied evidence, uncertainty, token counts and trace ID. No secrets or unnecessary personal data in prompts.

Tasks: parse candidate-approved resume into draft structured profile, normalize jobs, explain matches based on objective qualifications, draft truthful tailored statements, prepare form responses, identify missing information and later generate learning exercises. Candidate or recruiter verifies factual content. Do not infer protected traits, invent facts, or score job suitability based on protected characteristics. Human review, consent and permitted external channel are required before submission.

Prompt injection mitigation: treat job ads, resumes and websites as untrusted content; isolate instructions and data, schema-validate results, restrict tool calls and external destinations, deny secret extraction, enforce outbound allowlists and approvals outside the model.

Evaluation: synthetic golden set, factual consistency, evidence attribution, omission and hallucination rate, formatting, accessibility, privacy, fairness and injection tests. Compare with baseline; choose model per task and budget. No release solely on model-reported quality. Preserve reproducibility with model/prompt versions. Clearly display uncertainty and abstain if evidence unavailable.

Browser automation: Playwright only for authorized workflows and test environments. Prefer official APIs. No anti-bot evasion, CAPTCHA solving, credential sharing or terms circumvention. Pause on unexpected consent or ambiguous outcome. Human-operated manual fallback.
