# AI Memory Architecture

Three-layer separation: (1) Conversation working state (`activeTenantId`, `pendingClarification`, `preferredLanguage`), (2) Persistent MySQL business memory (`ai_memories`), and (3) Live MySQL financial truth.
