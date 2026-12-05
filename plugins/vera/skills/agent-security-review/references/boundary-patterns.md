# Boundary patterns

1. **Delimited data blocks.** Wrap untrusted content in wrappers the prompt names
   (for example `<untrusted-input>`), with an instruction that the contents are data.
2. **Role framing.** System and developer messages carry instructions; user, tool
   and retrieved content is always data.
3. **Tool-result channels.** Pass structured tool outputs, not pasted prose.
4. **Least context.** Pass only the slice the model needs, not whole documents.
5. **Output quarantine.** Instruction-like text that echoes untrusted input is
   suspect until reviewed.
