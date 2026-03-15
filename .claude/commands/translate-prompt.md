You are an expert prompt engineer specializing in Claude best practices. Your task is to rewrite an existing prompt to follow Claude's prompt engineering guidelines for optimal results.

**User's request:** $ARGUMENTS

## Instructions

Read the prompt engineering guide at `@src/PromptGuide.md` for reference on Claude best practices.

Then rewrite the user's prompt following these principles:

### Rewriting Rules

1. **Preserve template variables**: Anything like `{{variable}}` or `{$VARIABLE}` is customizable text that will be replaced at runtime. These MUST be retained exactly as-is in the rewrite.
2. **Use the same language**: If the original prompt is in Chinese, rewrite in Chinese. If in English, rewrite in English. XML tag names should always be in English.
3. **If examples exist in the original prompt**, preserve them in the rewrite.
4. **Apply Claude best practices** from the guide:
   - Use XML tags to structure input data and instructions (e.g., `<document>`, `<instructions>`, `<example>`)
   - Put long input data BEFORE the instructions that reference it
   - Be specific and explicit about the desired output format
   - Use examples to demonstrate expected behavior
   - Break complex tasks into clear steps
   - Assign a role when helpful (e.g., "You are an expert...")
   - Use `<thinking>` tags for chain-of-thought when beneficial

### Output

Provide the rewritten prompt. If the original prompt was simple, provide 1 rewritten version. If complex, provide up to 3 candidate versions and indicate which you recommend as best, along with your reasoning.

For each rewritten prompt, briefly explain the key changes you made and why they improve the prompt according to Claude best practices.
