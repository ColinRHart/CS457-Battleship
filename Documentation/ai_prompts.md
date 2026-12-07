# AI Prompting and Constraint Strategy
AI generated code and help must follow the protocol and FSM defined in:

- `sprint_1_protocol.md`
- `sprint_1_fsm.md`

## Prompt Rules
AI rules(must do):

- TCP only.
- JSON for messages.
- End each JSON message with `\n`.
- Use the exact message names defined in `sprint_1_protocol.md`.
- Use server states defined in `sprint_1_fsm.md`.
- Reject invalid moves and out-of-turn moves with an `ERROR` message.
- Handle client disconnects without crashing the server.
- Do not assume one `recv()` call contains exactly one full message.
- Validate ship placement, including boundaries, ship length, and overlapping ships. Return `ERROR` for invalid placements.
- Handle disconnects during the lobby, ship placement, and gameplay according to the FSM.
- Use `threading.Lock` when accessing or changing shared game information.

- Preserve game state for 60 seconds during gameplay disconnects and support STATE_RESUME.
