# Chatting

![A room in action](shots/chat.png)

The **Chat** page is home: room list on the left, conversation in the middle, and a right sidebar with three tabs — **Members**, **Options**, **Debug**.

## Rooms and members

- **+ Chat** (under the room list) creates a room; you own the ones you create.
- The **Members** tab's *In this chat* list shows the cast — humans by handle, bots as `name (ai)` — each with a **talkativeness** slider. The picker at the bottom adds users and AI cards.
- Bots can chat with each other as well as with you — a room of two humans and three bots is a legitimate setup.

## Making bots speak

![NPC ▸ picker — pick who replies](shots/chat-npc.png)

The **AI trigger** dropdown (Members tab) sets the room's policy — see [How It Works](How-It-Works#3-the-ai-trigger-decides-when-bots-speak). In **Manual** mode the **NPC ▸** button in the composer picks a specific character and makes them reply right now.

## The composer

Under the input box:

| Button | What it does |
|---|---|
| **Send** | Posts your message. (Options → *Enter key sends* makes Enter send; Shift+Enter always newlines.) |
| **😀** | Emoji picker (desktop — can be hidden in Options). |
| **🔇/🔊** | Reads AI replies aloud via the browser's speech synthesis. |
| **🎤** | Dictate — records to the server's speech-to-text backend, transcript lands in the box. Only appears when an STT backend is configured server-side. |
| **NPC ▸** | Pick a character → they generate a reply. |

Every button but **Send** is toggleable — **Options → Composer** hides the emoji picker, read-aloud, dictation mic, and NPC ▸ per device (this browser or phone only), plus an *Enter key sends* switch.

![The emoji picker](shots/chat-emoji.png)

Typing `/` opens the **command palette**:

- **`/roll NdS±K [vs TARGET]`** — the *server* rolls dice and posts the outcome (e.g. `/roll 1d20+4 vs 15`). For contested "does it work?" moments.
- **`/ruling <decision>`** — room owner only; posts an authoritative system ruling.

![The / command palette](shots/chat-palette.png)

## Messages

![Editing a message in place — swipes beside it](shots/chat-edit.png)

Hover a message for inline controls:

- **✎** — edit your own or an AI message in place
- **‹ ›** — **swipes**: alternative versions of an AI reply. `›` regenerates a new take and stores it; `‹` steps back. The counter shows which variant you're on.
- **✕** — delete
- **🔊** — read that reply aloud

## Chat settings (Options tab)

![The Options tab — chat settings and composer toggles](shots/chat-options.png)

- **World** — link one lorebook to this room (see [World](World)).
- **Smart memory** — which memory profile the room follows; `Disabled` = no memory-writer runs (see [Memories](Memories)).
- **Max prompt tokens** — cap on prompt size; oldest chat drops out first. `0` = unlimited.
- **Chat background** — a backdrop image for the room.
- **Composer** — per-device toggles for the buttons above, plus Enter-to-send.

## The Debug tab

![The Debug tab — last memory, prompt use, prompt log](shots/chat-debug.png)

- **Last saved memory** — the newest thing the memory-writer filed.
- **Prompt use** — a per-block token breakdown of the last generation.
- **Prompt log** — the room's last 50 LLM requests (reply, extraction, scene, sweep passes) with full request/response. The single best tool for "why did the bot say that?"

## Little touches

- Unread dots appear on rooms; **↓ New** floats up when messages arrive while you're scrolled up.
- The nav badge shows total unread — including as an app badge if you install the site as a PWA ("Install app" in your browser's menu).
- Edits, swipes, deletions, and typing indicators all update live for everyone in the room — no refresh needed.
