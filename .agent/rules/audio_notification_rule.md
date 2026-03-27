# Audio Notification Rule

Whenever you complete a major task, finish an implementation plan, or provide a final walkthrough, you MUST:

1. **Generate a concise summary**: Create a one or two-sentence summary of what you accomplished.
2. **Speak the summary**: Use the `text_to_speech` tool from the `elevenlabs` MCP server to read this summary aloud.
3. **Instruction format**: "He terminado la tarea: [Resumen corto]".

> [!TIP]
> This ensures the user is notified by voice even if they are not looking at the screen.
