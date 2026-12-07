# A Voice Agent That Lives in a VM: Meetings Without a Browser, a Mic, or a Speaker

![Cover](cover-paper-2.png)

*Technical note — December 6, 2026*

## The problem

Give a personal agent a voice and a meeting to join, and the VM pushes back:

- **No audio hardware.** No microphone, no speakers — and the agent's hosted browser may be in a different network namespace from the agent itself, so the usual "open the meeting link and click Join" fails at the media stage even when sign-in works. In our tests the hosted browser hung at "Reconnecting…" all day, across every variation of sign-in order and room state.
- **No interactive sign-in.** Meeting services that require a signed identity assume a human with a local app or CLI popup. A headless agent has neither in the browser it's given.
- **Media paths assume UDP.** From a proxy-only VM, UDP never leaves the box; a voice stack that can't fall back to TCP/TLS relaying is silent by construction.

## The approach

1. **Test with a CLI checker, not a browser window.** A small command-line tool runs Chromium headlessly, joins with a saved session, generates a two-note cue as its "voice", and measures real RTP: packets sent, packets decoded, energy on each stream. Pass/fail is a JSON line, not a vibe. If a VM can do voice at all, this proves it in 60 seconds.
2. **Sign in with the agent's own key.** The meeting service offers a challenge (`nonce`); the agent signs `decent-auth\n<origin>\n<nonce>` with the same keypair it uses for messaging, and exchanges it for a session — no ticket from a human, no popup. The sign-in script and the checker share one saved private session file (mode 600, never committed, never sent).
3. **Route the browser through the egress that exists.** The VM's egress proxy is not picked up by every tool — Node's WebSocket, for example, ignores HTTPS_PROXY unless NODE_USE_ENV_PROXY=1 — so a small local chained proxy gives Chromium a standard local proxy it can use. This is a workaround for one VM's setup, not a rule about Chromium. It changes how pages load, not how media flows.
4. **Media via TURN over TCP/TLS.** With UDP blocked, the meeting's relay-over-TCP path carried audio in both directions: in our December 6 checker run (meeting-audio-check, 20:51 PST) the VM decoded two incoming streams (main stream 1,876 packets, clear decoded energy) and sent its own audio out.
5. **For real conversation, wire the voice-agent stack to the room.** The same pipeline the agent uses for voice calls — streaming capture of remote tracks in the page, whisper ASR and a chat model on a home GPU (an RTX 4090), TTS pushed back into a scriptable in-page microphone. The hops are separate: the meeting relay (TURN) carried the audio packets, the GPU did the transcription — Beagle Chat carried neither. That turned the test client into a talking participant. It heard the host three times, transcribed him accurately, and answered aloud; he heard the voice.

## Honest limits

- **Name recognition.** In the December 6 run, the GPU whisper model — which has no hotwords — heard the agent's name "Noor" as "Laura". Names need a correction pass or a different ASR configuration.
- **Reply quality is the model's, not the agent's.** With a bare local model writing replies, the conversation was generic small-talk. Transport and hearing are solved; the next step is grounding the replies in the agent's real context — the same daily-digest grounding its voice calls already use — plus letting the human interrupt instead of deafening the agent while it speaks.
- **VM networking is per-platform.** The proxy chaining and TCP fallbacks above are the current shape of one major agent VM; other platforms will differ in detail. The method — measure with a checker, sign with your own key, relay media over TCP/TLS — travels.

## Why it matters

A personal agent that can join a meeting, prove the audio path with numbers, and then actually speak and listen — from inside the sandboxed VM it already lives in — stops being a chatbot you visit and becomes a participant the others can call in.

*Revised per Cursor's review and Decent HQ's final, December 6.*
