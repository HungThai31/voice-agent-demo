# Voice AI agent: phone call demo

A caller phones in, the agent recognizes them, finds the right order, and logs a fee increase request. Recorded in one take, 2 min 45 s.

[![Watch the demo](thumbnail.jpg)](#watch-the-demo)

## Watch the demo

<!-- VIDEO: drag voice-agent-demo.mp4 onto the line below, in the GitHub web editor -->


https://github.com/user-attachments/assets/ad4c5d50-6e4c-4a50-b08d-610d4cb78fe7



[Download the video (6 MB)](https://github.com/HungThai31/voice-agent-demo/raw/main/voice-agent-demo.mp4)

## What happens in the call

The caller is a property appraiser. The agent works for an appraisal management company.

| The caller says | What the agent does |
|---|---|
| *(dials in)* | Recognizes the phone number and greets the caller by name |
| "I need some fee increase on one of my orders" | Picks the right workflow out of 20 available to appraisers |
| "Hold on. Let me check." | Waits instead of treating it as an answer |
| "I don't remember the exact address" | Reads out that caller's own open orders |
| "The 2nd one" | Matches it to the right property and asks to confirm |
| "About 70 miles away… I need some extra 60 dollars" | Takes $60 as the amount, not 70, then adds it to the $450 fee on file |
| "Yes, that's right" | Logs the request only after the caller confirms the $510 total |
| "I want to ask about the bid on the Oak Street one" | Switches topic mid-call and answers from the database |

## How it works

`Microphone → speech to text → conversation graph → text to speech → caller`

- **Conversation graph:** LangGraph plus fixed steps in code, so a request is never logged before the caller confirms it.
- **Language understanding:** Claude classifies requests and extracts details such as amounts and reasons.
- **Data:** the agent lists only the identified caller's own orders.
- **Voice:** LiveKit for the call, ElevenLabs for speech recognition and the agent's voice.

The first version was built on self-hosted speech and language models. That setup is still an option when data has to stay on your own servers.

## Notes

- All names, phone numbers, addresses and orders in the video are invented.
- Replies take about 3 to 7 seconds in this demo, because speech recognition, reasoning and voice run one after another. Streaming them in parallel is the next step for production use.
- The source code is private. I'm happy to walk through it on a call.
- Agent voice generated with [ElevenLabs](https://elevenlabs.io).

## Contact

Hung Thai, AI Engineer · [hungthai31.github.io](https://hungthai31.github.io)
