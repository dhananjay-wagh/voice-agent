# Voice Agent

We’re building an AI receptionist you can talk to in a browser. The first demo will let you ask about opening hours, interrupt the answer and hear the corrected reply.

**Start here:** [AGENTS.md](AGENTS.md) contains the team rules, task list and progress. Open this repository in Codex and say **“Start my next task.”** If Codex asks who you are, reply with Dhananjay or Ranjeet.

## Offline audio replay

From the repository root, run the tests with Python 3.11 using only the standard library.

```sh
python -m unittest discover -s services/voice-engine -v
```

The test sends a tone, silence and a second tone to an in-memory receiver in 20 ms frames. It runs without network access, credentials, a microphone or speakers. Expect four tests and an `OK` result. The browser and live audio services are still pending.
