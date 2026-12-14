# Voice Agent

We’re building an AI receptionist you can talk to in a browser. The first demo will let you ask about opening hours, interrupt the answer and hear the corrected reply.

**Start here:** [AGENTS.md](AGENTS.md) contains the team rules, task list and progress. Open this repository in Codex and say **“Start my next task.”** If Codex asks who you are, reply with Dhananjay or Ranjeet.

## Offline audio replay

From the repository root, run the tests with Python 3.11 using only the standard library.

```sh
python -m unittest discover -s services/voice-engine -v
```

The test sends a tone, silence and a second tone to an in-memory receiver in 20 ms frames. It runs without network access, credentials, a microphone or speakers. Expect four tests and an `OK` result.

## Local LiveKit check

Use Python 3.11 and a dedicated [local LiveKit server](https://docs.livekit.io/transport/self-hosting/local/) (tested with Windows x64 server 1.14.0). In PowerShell, run these commands from the repository root with your virtual environment active and `livekit-server` on PATH.

```powershell
python -m pip install -r services/voice-engine/requirements.txt
$env:LIVEKIT_API_KEY = "locald1"
$env:LIVEKIT_API_SECRET = [guid]::NewGuid().ToString("N")
$env:LIVEKIT_KEYS = "locald1: " + $env:LIVEKIT_API_SECRET
$server = Start-Process livekit-server -ArgumentList '--bind 127.0.0.1 --node-ip 127.0.0.1' -WindowStyle Hidden -PassThru
try {
    Start-Sleep -Seconds 1
    if ($server.HasExited) { throw "Local server failed to start" }
    python services/voice-engine/check_livekit.py
} finally {
    if (!$server.HasExited) { Stop-Process -InputObject $server }
}
```

Use a fresh shell and close it afterward to discard the temporary credentials. The check registers a named worker, dispatches it into a unique room and publishes a synthetic 400 Hz microphone track. It verifies the 1 kHz reply and waits for the worker job to end after hangup. No physical audio device or cloud account is needed. The authorized browser test remains a separate D1/R1 checkpoint.
