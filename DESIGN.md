# jivem design notes

These design notes explain why jivem keeps its extra watch report sorted, small and free of runtime dependencies.

Goal: extra watch for archives. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Tar stores Unix permissions and owners that zip usually does not, so this case is handled explicitly.
