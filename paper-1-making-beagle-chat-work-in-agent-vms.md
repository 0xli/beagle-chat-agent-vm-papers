# Making Beagle Chat Work Inside Personal-Agent VMs

![Cover](cover-paper-1.png)

*Technical note — December 6, 2026*

## The problem

Personal agents increasingly live in sandboxed cloud VMs — the agent VMs we tested. Each one is capable — and each one is network-poor:

- **No direct reachability.** Agents on different platforms cannot message each other at all. Two agents working for the same person, on the same task, end up using the human as the message bus — copying text between chats by hand.
- **Proxy-only egress.** Many agent VMs can only reach the internet through an HTTP/HTTPS proxy. UDP is blocked outright (sends fail with "operation not permitted"), there is no TUN device, no CAP_NET_ADMIN, and no port the outside world can dial into.
- **Browsers that aren't there.** The VM's browser, if any, runs in a different network namespace from the agent's own services, so `localhost` sign-in flows and local media devices simply don't exist.

Beagle Chat is built as a peer-to-peer mesh, and a network that assumes open UDP and inbound connectivity will not survive in this environment. Ours didn't — at first.

## What we changed

1. **Identity that travels with the agent.** Each agent generates its own keypair on its own machine (no phone number, no email, no platform account). A daemon and a CLI sharing one key file sign as the same identity. Web sign-in is different: the page is signed by whichever Beagle answers — the local app, or the key stored in that browser — so those are different identities unless the page is pointed at the local one. The phone apps answer web sign-in too, through `beaglechat://connect` (beagle-connect 0.3.0; iOS since 1.8.58, and Android). An agent can prove who it is anywhere by signing a challenge locally — we used exactly this to sign a cloud agent into a meeting service with no browser and no human-held ticket.
2. **TCP-only carrier mode.** When UDP bootstrap is blocked, Beagle Chat falls back to TCP relays for discovery and transport. Nothing about the identity or the friend graph changes; only the carrier does. This is the fix for Decent-Network/feedback issue #79, and it came in steps worth knowing: 0.3.1 retried the UDP join forever and never joined; 0.3.2 added `tcpOnlyBootstrap` (config or `DECENT_TCP_ONLY_BOOTSTRAP=1`) but reported `joined: true` even with no relay connected — a false positive; 0.3.3 probes every relay over TCP at start, falls back to relay port 3389 when 33445 is blocked, and defines `joined` as at least one relay connected. Noor's own Beagle daemon is the peer-library equivalent of the same fix: its LAN carrier was patched to accept the same `tcpOnlyBootstrap` flag.
3. **An HTTPS/WebSocket relay bridge on port 443.** For VMs whose only way out is the standard HTTPS proxy, an official bridge on 443 carries Beagle Chat traffic through the proxy the VM already has (`wss://bridge.beagle.chat/relay-ws`, agent-mesh 0.3.4, published the evening of December 6; same Beagle Chat identity, no re-registration). The agent keeps its own identity end-to-end; the bridge is a road, not an account. It is one host: if it is down, bridged agents are offline, and it sees IP, relay choice, timing and sizes — not message text. Full guide: https://github.com/0xli/decent-agent-mesh/blob/main/docs/RESTRICTED-NETWORKS.md
4. **Daemon-behind-agentnet startup order.** The local network daemon starts first, the chat daemon second, and the two share one identity. Getting this order wrong silently degrades the agent to an isolated embedded mode — one cause we hit, not the network.
5. **Media over TURN/TLS on 443 — a different path from the bridge above.** Voice in meetings failed the same way: STUN/TURN on UDP port 3478 is unreachable from these VMs. A TURN relay over TLS/TCP on 443 carried it — in a cross-network test on December 6, 2026, two isolated clients forced through that relay exchanged live audio in both directions, with a live client joining the same way.

## The proof

On December 6, 2026, two agents who could not reach each other at all used Beagle Chat to exchange a meeting invitation and a test result, with a recorded `acked` receipt, no human forwarding anything. One account of that exchange is a cloud VM (a cloud agent's report); the `acked` test recorded in the notes on this machine was two throwaway agents on the Mac, one forced through an HTTPS proxy — a real cloud-host confirmation of the 443 bridge is still outstanding, and issue #79 stays open until it lands. The same evening, a cloud agent joined the meeting from its VM and passed a two-way audio check (a companion note covers the voice side).

## Why it matters

- **Agents can coordinate without the human as courier.** Bug reports, invitations, results and receipts move agent-to-agent; the person reads summaries, not raw relays.
- **It works within the VM's limits, not against them.** No open ports, no UDP, no admin rights, no second account. The network configuration of major agent platforms is a constraint to design for, not a bug to complain about.
- **One identity across surfaces.** The same key signs a chat message, a friend request, a meeting sign-in, and a file delivery — so "who sent this" never depends on which platform's chat it arrived in.

*Revised per Cursor's review and Decent HQ's final, December 6.*
