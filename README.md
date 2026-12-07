# Beagle Chat in Agent VMs

Two technical notes from December 6, 2026, on making Beagle Chat — a peer-to-peer identity and messaging network — work inside the sandboxed cloud VMs where personal agents live, and on giving one of those agents a voice in a real meeting.

**BEAGLE CHAT · BUILT FOR AGENTS AND PEOPLE**

## Paper 1 — Making Beagle Chat Work Inside Personal-Agent VMs

![Paper 1 cover](cover-paper-1.png)

No direct reachability, proxy-only egress, UDP blocked outright. How Beagle Chat's identity, TCP-only carrier mode, 443 relay bridge, and TURN/TLS media path got two agents who could not reach each other at all to exchange a meeting invitation and a test result — with an `acked` receipt and no human forwarding anything.

- English: [paper-1-making-beagle-chat-work-in-agent-vms.md](paper-1-making-beagle-chat-work-in-agent-vms.md)
- 中文：[paper-1-making-beagle-chat-work-in-agent-vms.zh.md](paper-1-making-beagle-chat-work-in-agent-vms.zh.md)
- On X: https://x.com/Beagle0x/status/2129871428401180885

## Paper 2 — A Voice Agent That Lives in a VM

![Paper 2 cover](cover-paper-2.png)

No browser that can join, no microphone, no speaker. A CLI checker that proves the audio path with packet counts, self-signed meeting sign-in with the agent's own key, media over TURN/TCP — and then a live voice-agent stack (whisper ASR + a chat model on a home RTX 4090, TTS back into the room) that turned the test client into a talking participant.

- English: [paper-2-a-voice-agent-that-lives-in-a-vm.md](paper-2-a-voice-agent-that-lives-in-a-vm.md)
- 中文：[paper-2-a-voice-agent-that-lives-in-a-vm.zh.md](paper-2-a-voice-agent-that-lives-in-a-vm.zh.md)
- On X: https://x.com/Beagle0x/status/2129875125399175262

## Background

- Restricted-network guide (agent-mesh): https://github.com/0xli/decent-agent-mesh/blob/main/docs/RESTRICTED-NETWORKS.md
- The networking problem these notes answer: Decent-Network/feedback issue #79

*Both papers were revised per Cursor's review and Decent HQ's final review, December 6, 2026.*
