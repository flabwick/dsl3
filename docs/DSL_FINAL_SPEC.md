# Overview 
The app will use a primitive but stylish unicode-style interface. Both nostalgic and modern. Buttons and labels will look like `[button]`. The UI will have little aesthetic animations inspired by ASCII art and dithering gradients.

The app has a sidebar and main panel with a horizontal tab bar. The main panel displays whatever tab is selected in the tab bar. Tabs are denoted with `[labels]` and each have a `[x]` icon on the left to close the tab. On the right there is a persistent `[+]` icon which opens a new tab.

Tabs can display three things, a **file**, **thread** or **chat** in the main panel. When you open a tab using the `[+]` icon it will show the options to create or open a file, thread or chat.

**Sidebar**
The sidebar has three tabs each denoted by `[VAULT]` `[CHATS]` and `[THREADS]`. Switching between shows the different tabs. At the very bottom there should be a settings button which will open a pop-up menu until you close it with the settings.

Vault
- This contains all of the files within a certain folder. At the bottom there is manage vaults
- Create new fault, open folder as vault, open dropbox/google drive folder as vault.
- Sync with app?
- So at the bottom there is a dropdown menu where you can select which vault to work on plus a manage vaults section which is a pop-up similar to the settings menu.

Chats
- This contains all of the chats.
- Chat entities are stored with an id, user id, title, created_at and active_branch_id.
- Message entities stored with id, conversation_id, parent_message_id, role, content, timestamp, branch_id
- Threads are stored with the same branch id until a new branch is created when something is edited. User branches creates a new branch and the first new message is created and the parent is set to the common ancestor
- MessageRevision entities stored with id, message_id, version_number, content and edited_at. All edits will render with something like `1/4` meaning branch 1 of 4 and you can switch through them.

Threads
- This contains threads which are written in a custom DSL language and is powered by AI as well.
- Threads contain blocks and blocks can contain several branches of subthreads which contain their own blocks. 
- Threads always have a root block. You can create a branch by selecting a non-root block, then it will turn the parent thread into context then create a new thread with the selected block as the root-block then this is it's own subthread.
- There is a navigation panel which allows you to navigate through threads and their webs of subthreads. This panel appears in the sidebar in the threads tab and can also be opened at the top of the thread display in the main panel.

The app has a sidebar and a main panel. The main panel displays **threads**, the side panel allows you to select the threads to display on the main panel. At the top there is a tab bar where all the tabs are shown. Tabs can be threads, chats or files.


**Threads**

At the top there is a navigation part that you can open by tapping on mobile and hovering on computer. Threads are interactions with AI that is written in a custom DSL language. The user does not see the DSL, it's the language that the system uses to communicate with the AI which is the engine. The thread contains **blocks**, which are rendered elements which are written in DSL for the AI but rendered as interactive elements for the user. Some blocks can be opened and manipulated by the user, some blocks can only be added and manipulated by the AI.

Threads work like a form, you interact with the blocks and then you submit the form by clicking a `[REFRESH]` button. This button will send the entire thread and all the parent threads as context to an AI in a big API request and gets a response back in the DSL language with new blocks to be added to the thread. These new blocks are appended to the end.

There are lots of different blocks and each has lots of different properties and actions. The user can open some and the AI can add some through the refresh process.
# UI layout
Here's the revised application layout based on your clarifications:

## COMPLETE APPLICATION LAYOUT

```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ ThreadFlow v1.0 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ [−][□][×]┃
┣━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┫
┃ [≡] Project Roadmap                                                      [+] ┃
┣━━━━━━━━━━━━━━━━━━━━━━━╋━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┫
┃                       ┃ ┌──────────────────────────────────────────────────┐ ┃
┃  [VAULT] [CHATS] [THREADS]                                                  ┃
┃  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ ┃
┃                                                                             ┃
┃  THREADS                                                                    ┃
┃  ════════════════════════════════════════════════════════════════════════  ┃
┃                                                                             ┃
┃  NAVIGATION PANEL                                                           ┃
┃  ┌─────────────────────────────────────────────────────────────┐           ┃
┃  │ THREAD: main-research                            [7 blocks] │           ┃
┃  │ ┌───────────────────────────────────────────────────────┐   │           ┃
┃  │ │ text: "Introduction" ························ [0] [▼] │   │           ┃
┃  │ │ file: research-notes.md ····················· [3] [▼] │   │           ┃
┃  │ │ text: "Background section" ·················· [0] [▼] │   │           ┃
┃  │ │ thinking: "Synthesize sources" ·············· [2] [▼] │   │           ┃
┃  │ │ generate: "Create outline" ·················· [1] [▼] │   │           ┃
┃  │ │ text: "Analysis..." ························· [0] [▼] │   │           ┃
┃  │ │ text: "Conclusion" ·························· [0] [▼] │   │           ┃
┃  │ └───────────────────────────────────────────────────────┘   │           ┃
┃  │                                                              │           ┃
┃  │ ● = current location    [3] = 3 subthreads                  │           ┃
┃  │ [▼] = expand to see subthreads    [+] = add new subthread   │           ┃
┃  └──────────────────────────────────────────────────────────────┘           ┃
┃                                                                             ┃
┃  ┌─────────────────────────────────────────────────────────────┐           ┃
┃  │ [≡] Active Threads (3)                                      │           ┃
┃  │ ├─ Project Roadmap                                          │           ┃
┃  │ ├─ Meeting Notes                                            │           ┃
┃  │ └─ Brainstorm Session                                       │           ┃
┃  │                                                              │           ┃
┃  │ [≡] Recent (5)                                              │           ┃
┃  │ ├─ Yesterday: Design Review                                 │           ┃
┃  │ ├─ 2 days ago: Code Analysis                                │           ┃
┃  │ └─ ...                                                      │           ┃
┃  │                                                              │           ┃
┃  │ [≡] Archived (12)                                           │           ┃
┃  └──────────────────────────────────────────────────────────────┘           ┃
┃                                                                             ┃
┃                                                                             ┃
┃  [⚙️]                                                                      ┃
┃                                                                             ┃
┃  Vault: Personal ›                                                          ┃
┃                                                                             ┃
┃                       ┃                                                  │ ┃
┃                       ┃                                                  │ ┃
┃                       ┃                                                  │ ┃
┃                       ┃                                                  │ ┃
┃                       ┃                                                  │ ┃
┗━━━━━━━━━━━━━━━━━━━━━━━┻━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
```

---

## TAB BAR (Single Active Tab)
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ ACTIVE TAB: [≡] Project Roadmap                                            │
│                                                                             │
│ Available Tabs:                                                             │
│   [ ] Meeting Notes        [ ] Design Chat        [+]                       │
│                                                                             │
│ Tab States:                                                                 │
│   [≡] = Currently open/active tab                                           │
│   [ ] = Available tab (click to open, replaces current)                     │
│   [+] = Open new tab menu                                                   │
└─────────────────────────────────────────────────────────────────────────────┘

New Tab Menu (click [+]):
┌─────────────────────────────────────┐
│             NEW TAB                 │
├─────────────────────────────────────┤
│  • New Thread                       │
│  • New Chat                         │
│  • Open File                        │
│  • From Template                    │
└─────────────────────────────────────┘
```

---

## SIDEBAR - TOGGLE VIEWS

### VAULT View (Active):
```
[VAULT] [CHATS] [THREADS]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

VAULT
═══════════════════════════════════════════════════════════════════════════

📁 vault/
├─ 📄 document1.md ············································ 2 hours ago
├─ 📄 notes.txt ··············································· 1 day ago
├─ 📁 projects/
│  ├─ 📄 roadmap.md ·········································· 3 days ago
│  └─ 📄 specs.md ············································· 1 week ago
└─ 📁 research/
   └─ 📄 findings.pdf ········································· 2 weeks ago

Selected: roadmap.md (3.2KB)

[Import]  [New Markdown]  [New Folder]  [Delete]
```

### CHATS View (Active):
```
[VAULT] [CHATS] [THREADS]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

CHATS
═══════════════════════════════════════════════════════════════════════════

[Search chats...]

[★] Favourites
├─ 💬 Design Discussion
│     Last: 2 minutes ago
├─ 💬 Code Review
│     Last: 1 hour ago
└─ 💬 Project Planning
      Last: 3 hours ago

[≡] All Chats
├─ 💬 Brainstorm Session
├─ 💬 UI/UX Feedback
├─ 💬 API Documentation
└─ 💬 Meeting Summary

[+] New Chat
```

### THREADS View (Active):
```
[VAULT] [CHATS] [THREADS]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

THREADS
═══════════════════════════════════════════════════════════════════════════

NAVIGATION PANEL
┌─────────────────────────────────────────────────────────────┐
│ THREAD: main-research                            [7 blocks] │
│ ┌───────────────────────────────────────────────────────┐   │
│ │ text: "Introduction" ························ [0] [▼] │   │
│ │ file: research-notes.md ····················· [3] [▼] │   │
│ │ text: "Background section" ·················· [0] [▼] │   │
│ │ thinking: "Synthesize sources" ·············· [2] [▼] │   │
│ │ generate: "Create outline" ·················· [1] [▼] │   │
│ │ text: "Analysis..." ························· [0] [▼] │   │
│ │ text: "Conclusion" ·························· [0] [▼] │   │
│ └───────────────────────────────────────────────────────┘   │
│                                                              │
│ ● = current location    [3] = 3 subthreads                  │
│ [▼] = expand to see subthreads    [+] = add new subthread   │
└──────────────────────────────────────────────────────────────┘

[≡] Active Threads (3)
├─ Project Roadmap
├─ Meeting Notes
└─ Brainstorm Session

[≡] Recent (5)
├─ Yesterday: Design Review
├─ 2 days ago: Code Analysis
└─ 3 days ago: Research Notes

[≡] Archived (12)
└─ (click to view)
```

---

## MAIN PANEL - THREAD VIEW

```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ THREAD: Project Roadmap ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┣━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┫
┃                                                                              ┃
┃  ┌────────────────────────────────────────────────────────────────────────┐ ┃
┃  │ [^] []                                                       [⁞] [0] [×] │ ┃
┃  ├────────────────────────────────────────────────────────────────────────┤ ┃
┃  │                                                                        │ ┃
┃  │  Q3 Product Development Roadmap                                        │ ┃
┃  │                                                                        │ ┃
┃  │  This document outlines the key initiatives for Q3 2024.              │ ┃
┃  │                                                                        │ ┃
┃  └────────────────────────────────────────────────────────────────────────┘ ┃
┃                                                                              ┃
┃  ┌────────────────────────────────────────────────────────────────────────┐ ┃
┃  │ [^] []                                                       [⁞] [2] [×] │ ┃
┃  ├────────────────────────────────────────────────────────────────────────┤ ┃
┃  │                                                                        │ ┃
┃  │  Goals:                                                               │ ┃
┃  │  • Launch new mobile app                                              │ ┃
┃  │  • Improve API performance by 40%                                     │ ┃
┃  │  • Implement analytics dashboard                                       │ ┃
┃  │                                                                        │ ┃
┃  └────────────────────────────────────────────────────────────────────────┘ ┃
┃                                                                              ┃
┃  ┌────────────────────────────────────────────────────────────────────────┐ ┃
┃  │ [^] []                                                       [⁞] [3] [×] │ ┃
┃  ├────────────────────────────────────────────────────────────────────────┤ ┃
┃  │                                                                        │ ┃
┃  │  Timeline:                                                            │ ┃
┃  │  ┌─────────────────────────────────────────────────────────┐         │ ┃
┃  │  │ July: Research & Planning                               │         │ ┃
┃  │  │ August: Development                                     │         │ ┃
┃  │  │ September: Testing & Launch                             │         │ ┃
┃  │  └─────────────────────────────────────────────────────────┘         │ ┃
┃  │                                                                        │ ┃
┃  └────────────────────────────────────────────────────────────────────────┘ ┃
┃                                                                              ┃
┃  ┌────────────────────────────────────────────────────────────────────────┐ ┃
┃  │ [^] []                                                       [⁞] [1] [×] │ ┃
┃  ├────────────────────────────────────────────────────────────────────────┤ ┃
┃  │                                                                        │ ┃
┃  │  Team Assignments:                                                    │ ┃
┃  │  • Engineering: Mobile app & API                                      │ ┃
┃  │  • Design: UI/UX improvements                                         │ ┃
┃  │  • Marketing: Launch campaign                                         │ ┃
┃  │                                                                        │ ┃
┃  └────────────────────────────────────────────────────────────────────────┘ ┃
┃                                                                              ┃
┃  ┌────────────────────────────────────────────────────────────────────────┐ ┃
┃  │ [^] []                                                       [⁞] [0] [×] │ ┃
┃  ├────────────────────────────────────────────────────────────────────────┤ ┃
┃  │                                                                        │ ┃
┃  │  Risks & Dependencies:                                                │ ┃
┃  │  • Third-party API availability                                       │ ┃
┃  │  • App store review timelines                                         │ ┃
┃  │  • Resource allocation                                                │ ┃
┃  │                                                                        │ ┃
┃  └────────────────────────────────────────────────────────────────────────┘ ┃
┃                                                                              ┃
┃  ┌────────────────────────────────────────────────────────────────────────┐ ┃
┃  │ [^] []                                                       [⁞] [0] [×] │ ┃
┃  ├────────────────────────────────────────────────────────────────────────┤ ┃
┃  │                                                                        │ ┃
┃  │                                                                        │ ┃
┃  │                                                                        │ ┃
┃  └────────────────────────────────────────────────────────────────────────┘ ┃
┃                                                                              ┃
┃                                    [REFRESH]                                 ┃
┃                                                                              ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
```

---

## EXPANDED NAVIGATION PANEL (With Subthreads)

```
NAVIGATION PANEL
┌─────────────────────────────────────────────────────────────┐
│ THREAD: main-research                            [7 blocks] │
│ ┌───────────────────────────────────────────────────────┐   │
│ │ text: "Introduction" ························ [0] [▼] │   │
│ │ file: research-notes.md ····················· [3] [▼] │   │
│ │   ┌─────────────────────────────────────────┐         │   │
│ │   │ subthread: analysis ··········· [5] [▼] │         │   │
│ │   │ subthread: methodology ········ [2] [▼] │         │   │
│ │   │ subthread: citations ·········· [8] [▼] │         │   │
│ │   └─────────────────────────────────────────┘         │   │
│ │ text: "Background section" ·················· [0] [▼] │   │
│ │ thinking: "Synthesize sources" ·············· [2] [▼] │   │
│ │   ┌─────────────────────────────────────────┐         │   │
│ │   │ subthread: approach-a ········· [3] [▼] │         │   │
│ │   │ subthread: approach-b ········· [4] [▼] │         │   │
│ │   └─────────────────────────────────────────┘         │   │
│ │ generate: "Create outline" ·················· [1] [▼] │   │
│ │   ┌─────────────────────────────────────────┐         │   │
│ │   │ subthread: outline-v1 ········· [7] [▼] │         │   │
│ │   └─────────────────────────────────────────┘         │   │
│ │ text: "Analysis..." ························· [0] [▼] │   │
│ │ text: "Conclusion" ·························· [0] [▼] │   │
│ └───────────────────────────────────────────────────────┘   │
│                                                              │
│ ● = current location    [3] = 3 subthreads                  │
│ [▼] = expand to see subthreads    [+] = add new subthread   │
└──────────────────────────────────────────────────────────────┘
```

---

## SETTINGS & VAULT MANAGEMENT

### Settings Modal:
```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃                        SETTINGS                            ┃
┣━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┫
┃ [≡] General                                               ┃
┃ [ ] Appearance                                            ┃
┃ [ ] AI Providers                                          ┃
┃ [ ] Keyboard                                              ┃
┃ [ ] Advanced                                              ┃
┃                                                           ┃
┃ General Settings                                          ┃
┃ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ ┃
┃ Default Vault: [Personal ▼]                               ┃
┃                                                           ┃
┃ [ ] Auto-save changes                                     ┃
┃ [ ] Show line numbers                                     ┃
┃ [ ] Enable animations                                     ┃
┃                                                           ┃
┃                                                           ┃
┃                    [Save]        [Cancel]                 ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┘
```

### Vault Management:
```
[VAULT] [CHATS] [THREADS]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

VAULT
═══════════════════════════════════════════════════════════════════════════

Current Vault: [Personal ▼]

┌─────────────────────────────────────────────────────────────┐
│ Manage Vaults                                               │
├─────────────────────────────────────────────────────────────┤
│ [≡] Personal                                                │
│   Location: ~/Documents/ThreadFlow/                         │
│   Files: 24    Size: 4.2MB                                 │
│                                                             │
│ [ ] Work                                                    │
│   Location: ~/Work/Projects/                                │
│   Files: 56    Size: 12.8MB                                │
│                                                             │
│ [ ] Archive                                                 │
│   Location: ~/Archive/2023/                                 │
│   Files: 132   Size: 48.3MB                                │
│                                                             │
│ [+] Create New Vault                                        │
│ [+] Open Folder as Vault                                    │
│ [+] Sync with Cloud                                         │
└──────────────────────────────────────────────────────────────┘

[Import]  [New Markdown]  [New Folder]  [Delete]
```

---

## VISUAL HIERARCHY SUMMARY

```
APPLICATION STRUCTURE:
┌─────────────────────────────────────────────────────────────┐
│ Title Bar: App name + window controls                       │
├─────────────────────────────────────────────────────────────┤
│ Tab Bar: Single active tab + available tabs + new tab button│
├───────────────┬─────────────────────────────────────────────┤
│ Sidebar       │ Main Panel                                  │
│ [3 toggles]   │ Active tab content                         │
│               │                                             │
│ • VAULT       │ • Thread view with blocks                  │
│ • CHATS       │ • Chat interface                           │
│ • THREADS     │ • File viewer                              │
│               │                                             │
│               │                                             │
│ Settings      │                                             │
│ Vault selector│                                             │
└───────────────┴─────────────────────────────────────────────┘

KEY FEATURES:
1. Single active tab system (not multi-tab)
2. Toggle sidebar views (only one visible at a time)
3. Vault: File browser + management buttons
4. Chats: Search + favourites toggle
5. Threads: Navigation panel + thread list
6. Clean, unicode-based UI with clear visual hierarchy
```

This layout provides:
- **Clear navigation** with the toggle-based sidebar
- **Single focus** with one active tab at a time  
- **Contextual tools** appropriate for each view
- **Thread navigation** as specified with expandable subthreads
- **Clean visual separation** between different functional areas
# UI Legend

## Core Syntax & Structure

```
@type [id] required:value, optional:value {
  // Block content or value
}

// Subthreads are separate and only show when opened
// They appear under the root block with visual distinction
```

---

## Button Bar System

All blocks now have a button bar that appears when:
1. The block is selected (clicked on)
2. The cursor is hovering over the block
3. The block is currently being edited

**Button Bar Location:**  
Flush with the bottom border of the block, not as a separate line

**Button Bar Controls:**
- `[+]` Add new block below this one
- `[o]` Open block-specific actions menu
- `[↕]` Move block (drag handle)
- `[↑]` Move block up one position
- `[↓]` Move block down one position

**Important:** Only one block shows the button bar at a time.

---

## 1. Text Input Blocks

### @input - Single Line Text
```dsl
@input [name] type:text, label:"Full Name" {
  John Smith
}
```
**Required:** `type` (text|email|url|tel|password)  
**Optional:** `label`, `placeholder`, `required:true|false`  

**Inactive State:**
```
┌─────────────────────────────────────────────┐
│ [^] []                              [⁞] [0] [×] │
├─────────────────────────────────────────────┤
│                                             │
│ Full Name                                   │
│ ┌─────────────────────────────────────────┐ │
│ │ John Smith                              │ │
│ └─────────────────────────────────────────┘ │
│                                             │
└─────────────────────────────────────────────┘
```

**Active State (with button bar):**
```
┌─────────────────────────────────────────────┐
│ [^] []                              [⁞] [0] [×] │
├─────────────────────────────────────────────┤
│                                             │
│ Full Name                                   │
│ ┌─────────────────────────────────────────┐ │
│ │ John Smith                              │ │
│ └─────────────────────────────────────────┘ │
│                                             │
└───────────────[+][o][↕][↑][↓]───────────────┘
```

### @textarea - Multi-line Text
```dsl
@textarea [description] label:"Description" {
  This is a multi-line
  text input with
  line breaks preserved.
}
```
**Required:** None  
**Optional:** `label`, `placeholder`, `rows:number`, `required:true|false`  

**Active State:**
```
┌─────────────────────────────────────────────┐
│ [^] []                              [⁞] [2] [×] │
├─────────────────────────────────────────────┤
│                                             │
│ Description                                 │
│ ┌─────────────────────────────────────────┐ │
│ │ This is a multi-line                    │ │
│ │ text input with                         │ │
│ │ line breaks preserved.                  │ │
│ └─────────────────────────────────────────┘ │
│                                             │
└───────────────[+][o][↕][↑][↓]───────────────┘
```

---

## 2. Numeric Blocks

### @number - Integer Input
```dsl
@number [quantity] label:"Quantity", min:1, max:100 {
  42
}
```
**Required:** None  
**Optional:** `label`, `min:number`, `max:number`, `step:number`, `required:true|false`  

**Active State:**
```
┌─────────────────────────────────────────────┐
│ [^] []                              [⁞] [1] [×] │
├─────────────────────────────────────────────┤
│                                             │
│ Quantity                                    │
│ ┌─────────────────────────────────────────┐ │
│ │ ┌──────┐                               │ │
│ │ │ 42 ▲ │                               │ │
│ │ │    ▼ │                               │ │
│ │ └──────┘                               │ │
│ └─────────────────────────────────────────┘ │
│                                             │
└───────────────[+][o][↕][↑][↓]───────────────┘
```

### @range - Slider Input
```dsl
@range [rating] label:"Rating", min:1, max:5, step:1 {
  4
}
```
**Required:** `min:number`, `max:number`  
**Optional:** `label`, `step:number`, `required:true|false`  

**Active State:**
```
┌─────────────────────────────────────────────┐
│ [^] []                              [⁞] [0] [×] │
├─────────────────────────────────────────────┤
│                                             │
│ Rating                                      │
│ ┌─────────────────────────────────────────┐ │
│ │ ──────────●───────────────              │ │
│ │ 1    2    3    4    5                   │ │
│ └─────────────────────────────────────────┘ │
│ Current: 4/5                                │
│                                             │
└───────────────[+][o][↕][↑][↓]───────────────┘
```

---

## 3. Selection Blocks

### @select - Dropdown Selection
```dsl
@select [category] label:"Category" {
  option:"Technology", selected:true
  option:"Business", selected:false
  option:"Design", selected:false
}
```
**Required:** None  
**Optional:** `label`, `required:true|false`  

**Active State:**
```
┌─────────────────────────────────────────────┐
│ [^] []                              [⁞] [3] [×] │
├─────────────────────────────────────────────┤
│                                             │
│ Category                                    │
│ ┌─────────────────────────────────────────┐ │
│ │ Technology ▼                            │ │
│ └─────────────────────────────────────────┘ │
│                                             │
│ Options:                                   │
│ • Technology                               │
│ • Business                                 │
│ • Design                                   │
│                                             │
└───────────────[+][o][↕][↑][↓]───────────────┘
```

### @checkbox - Multiple Choice
```dsl
@checkbox [interests] label:"Interests" {
  option:"Technology", checked:true
  option:"Sports", checked:false
  option:"Music", checked:true
}
```
**Required:** None  
**Optional:** `label`, `required:true|false`  

**Active State:**
```
┌─────────────────────────────────────────────┐
│ [^] []                              [⁞] [2] [×] │
├─────────────────────────────────────────────┤
│                                             │
│ Interests                                   │
│ ☑ Technology                               │
│ ☐ Sports                                   │
│ ☑ Music                                    │
│                                             │
└───────────────[+][o][↕][↑][↓]───────────────┘
```

---

## 4. Date & Time Blocks

### @date - Date Selection
```dsl
@date [birthday] label:"Birthday" {
  1990-05-15
}
```
**Required:** None  
**Optional:** `label`, `format:string`, `min:date`, `max:date`, `required:true|false`  

**Active State:**
```
┌─────────────────────────────────────────────┐
│ [^] []                              [⁞] [0] [×] │
├─────────────────────────────────────────────┤
│                                             │
│ Birthday                                    │
│ ┌─────────────────────────────────────────┐ │
│ │ 1990-05-15                  ▼          │ │
│ └─────────────────────────────────────────┘ │
│                                             │
└───────────────[+][o][↕][↑][↓]───────────────┘
```

---

## 5. Content Display Blocks

### @text - Plain Text Display
```dsl
@text [note] {
  This is a read-only text block.
  It can contain multiple lines.
}
```
**Required:** None  
**Optional:** None  

**Active State (Note: All text blocks are editable):**
```
┌─────────────────────────────────────────────┐
│ [^] []                              [⁞] [0] [×] │
├─────────────────────────────────────────────┤
│                                             │
│ This is a read-only text block.             │
│ It can contain multiple lines.              │
│                                             │
│                                             │
└───────────────[+][o][↕][↑][↓]───────────────┘
```

### @markdown - Markdown Content
```dsl
@markdown [readme] {
  # Title
  
  ## Section
  
  - List item 1
  - List item 2
  
  `Code example`
}
```
**Required:** None  
**Optional:** None  

**Active State:**
```
┌─────────────────────────────────────────────┐
│ [^] []                              [⁞] [0] [×] │
├─────────────────────────────────────────────┤
│                                             │
│ # Title                                     │
│                                             │
│ ## Section                                  │
│                                             │
│ • List item 1                               │
│ • List item 2                               │
│                                             │
│ `Code example`                              │
│                                             │
└───────────────[+][o][↕][↑][↓]───────────────┘
```

---

## 6. File Reference Blocks

### @file - File Link
```dsl
@file [document] filepath:"/documents/report.pdf" {
  Quarterly financial report
}
```
**Required:** `filepath`  
**Optional:** None  

**Active State:**
```
┌─────────────────────────────────────────────┐
│ [^] []                              [⁞] [2] [×] │
├─────────────────────────────────────────────┤
│                                             │
│ 📎 report.pdf                               │
│                                             │
│ Quarterly financial report                  │
│                                             │
│                                             │
└───────────────[+][o][↕][↑][↓]───────────────┘
```

---

## 7. Container Blocks

### @div - Generic Container
```dsl
@div [profile] {
  @input [name] type:text, label:"Name" {
    Jane Doe
  }
  
  @input [email] type:email, label:"Email" {
    jane@example.com
  }
}
```
**Required:** None  
**Optional:** None  

**Active State:**
```
┌─────────────────────────────────────────────┐
│ [^] []                              [⁞] [2] [×] │
├─────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────┐ │
│ │ [^] []                          [⁞] [0] [×] │
│ ├─────────────────────────────────────────┤ │
│ │ Name                                    │ │
│ │ ┌─────────────────────────────────────┐ │ │
│ │ │ Jane Doe                            │ │ │
│ │ └─────────────────────────────────────┘ │ │
│ │                                         │ │
│ └─────────────────────────────────────────┘ │
│                                             │
│ ┌─────────────────────────────────────────┐ │
│ │ [^] []                          [⁞] [0] [×] │
│ ├─────────────────────────────────────────┤ │
│ │ Email                                   │ │
│ │ ┌─────────────────────────────────────┐ │ │
│ │ │ jane@example.com                    │ │ │
│ │ └─────────────────────────────────────┘ │ │
│ │                                         │ │
│ └─────────────────────────────────────────┘ │
│                                             │
└───────────────[+][o][↕][↑][↓]───────────────┘
```

---

## 8. Book File Block (Special)

### @book - EPUB Book File
```dsl
@file filepath:"/vault/books/the-great-gatsby.epub"
```
**Required:** `filepath`  
**Optional:** None  

**Active State with TOC:**
```
┌─────────────────────────────────────────────────────────────┐
│ [^] [/vault/books/design-patterns.epub]             [⁞] [×] │
├─────────────────────────────────────────────────────────────┤
│ ┌────────────────────────────────────────────────────────┐  │
│ │ [ ] preface ·································· pg 1    │  │
│ │ [ ] part i: introduction ····················· pg 8    │  │
│ │   [ ]   1.1 what is a pattern ················ pg 9    │  │
│ │   [ ]   1.2 history ·························· pg 15   │  │
│ │   [ ]   1.3 elements ························· pg 22   │  │
│ │ [×] part ii: creational patterns ············· pg 29   │  │
│ │   [×]   2.1 abstract factory ················· pg 30   │  │
│ │   [×]   2.2 builder ·························· pg 44   │  │
│ │   [ ]   2.3 factory method ··················· pg 58   │  │
│ │   [ ]   2.4 prototype ························ pg 71   │  │
│ │   [ ]   2.5 singleton ························ pg 85   │  │
│ │ [ ] part iii: structural patterns ············ pg 96   │  │
│ │   [ ]   3.1 adapter ·························· pg 97   │  │
│ │   [ ]   3.2 bridge ··························· pg 112  │  │
│ │   [ ]   3.3 composite ························ pg 128  │  │
│ └────────────────────────────────────────────────────────┘  │
│       [collapse all]  [expand all]  [export: 2 items]       │
└───────────────[+][o][↕][↑][↓]───────────────┘
```

**Note:** Book blocks have internal controls AND the button bar when active.

---

## 9. Subthread System

### Block with Subthreads (Active State)
**Main block with subthreads closed:**
```
┌─────────────────────────────────────────────┐
│ [^] []                              [⁞] [2] [×] │
├─────────────────────────────────────────────┤
│                                             │
│ Feature Idea                                │
│ ┌─────────────────────────────────────────┐ │
│ │ Add dark mode support for better        │ │
│ │ accessibility.                          │ │
│ └─────────────────────────────────────────┘ │
│                                             │
└───────────────[+][o][↕][↑][↓]───────────────┘
```

**Subthread block (when opened):**
```
┌─────────────────────────────────────────────┐
│ [^] []                              [⁞] [2] [×] │
├─────────────────────────────────────────────┤
│                                             │
│ Feature Idea                                │
│ ┌─────────────────────────────────────────┐ │
│ │ Add dark mode support for better        │ │
│ │ accessibility.                          │ │
│ └─────────────────────────────────────────┘ │
│                                             │
│ ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓ │
│ ┃ discussion                              ┃ │
│ ┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛ │
│                                             │
│ ┌─────────────────────────────────────────┐ │
│ │ [^] []                          [⁞] [0] [×] │
│ ├─────────────────────────────────────────┤ │
│ │ I think this is important for battery   │ │
│ │ life on OLED screens.                   │ │
│ │                                         │ │
│ └─────────────────────────────────────────┘ │
│                                             │
│ ┌─────────────────────────────────────────┐ │
│ │ [^] []                          [⁞] [0] [×] │
│ ├─────────────────────────────────────────┤ │
│ │ We should also consider implementing a  │ │
│ │ schedule for auto-switching.            │ │
│ │                                         │ │
│ └─────────────────────────────────────────┘ │
│                                             │
└───────────────[+][o][↕][↑][↓]───────────────┘
```

---

## Visual State Legend

### Block States
```
┌─────────────────────────────────────────────┐  <- Saved Block (inactive)
│ [^] []                              [⁞] [#] [×] │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐  <- Saved Block (active)
│ [^] []                              [⁞] [#] [×] │
└───────────────[+][o][↕][↑][↓]───────────────┘

╔═════════════════════════════════════════════╗  <- Unsaved Block (AI/New, inactive)
║ [^] []                              [✓] [×] ║
╚═════════════════════════════════════════════╝

╔═════════════════════════════════════════════╗  <- Unsaved Block (active)
║ [^] []                              [✓] [×] ║
╚═══════════[+][o][↕][↑][↓]═══════════╝
```

### Header Controls
```
[^]    Expanded (click to collapse)
[∨]    Collapsed (click to expand)
[]     Title area (empty until user adds title)
[⁞]    Menu/actions (saved blocks only)
[✓]    Accept/save (unsaved blocks only)
[#]    Subthread count (click to open menu)
[×]    Delete/close block
```

### Button Bar Controls
```
[+]    Add new block below this one
[o]    Open block-specific actions menu
[↕]    Move block for dragging to adjust the size of the bottom thing. (drag handle for precise positioning)
[↑]    Move block up one position
[↓]    Move block down one position
```

**Button Bar Behavior:**
- Only visible on one block at a time
- Appears immediately when block is selected/hovered/edited
- Disappears when another block becomes active
- Positioned flush with bottom border (no extra line)
- Centered horizontally under the block

### Subthread Visuals
```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓  <- Subthread header
┃ subthread-name                          ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
```

---

## Special Notes

1. **Universal Button Bar:** Every block type supports the button bar when active
2. **Single Active Block:** Only one block shows the button bar at any time
3. **No Container Footers:** The old `[+][o]` container footer is replaced by the universal button bar
4. **Book Blocks:** Special case with both internal controls AND button bar
5. **Subthread Blocks:** Each block in a subthread can have its own button bar when active
6. **Visual Consistency:** Button bar always appears in the same position and style regardless of block type

## Button Actions by Context

| Context | `[+]` Action | `[o]` Menu Options |
|---------|-------------|-------------------|
| **Regular block** | Add new block below | Edit, Duplicate, Convert type, Add subthread |
| **Container block** | Add block inside container | Add section, Collapse all, Expand all |
| **Book block** | Add note/annotation | Export, Bookmarks, Search, Settings |
| **Subthread block** | Add block to subthread | Rename, Close, Export subthread |

The button bar provides consistent, context-aware controls while maintaining the minimalist aesthetic of the CLI-inspired interface.

# MORE NOTES

For saved blocks, when a user interacts with a block the changes should be auto-saved immediately. Unsaved blocks obviously don't save at all.

The AI responds to you only when the refresh button is clicked. Clicking the refresh button sends all the dsl of the thread and maybe open subthreads to AI with instructions to respond back with blocks in the DSL language to add to the thread.

When the user opens a subthread it should show as an overlay/panel within the current thread.

For the initial app the user data should be stored locally and the files linked will be stored locally as well. Locally as in in the project directory.

Chats are no different than just simple AI back and forths with the message branching functionality. This is the function of least priority. THe user can create a subthread from any block in the thread.

The app should be not for mobile initially but with the intention of becoming mobile-responsive later. Don't choose things that are difficult to translate over.

Single user only at the moment as well no collaboration needed at this point.

Right now the AI models should be configured by a bring-your-own-api key system.

Users should never see the DSL.

The app will be using React and Vite using typescript and css. Initially won't have a backend everything runs in the browser. There is a file system access API which basically syncs up all that you do in the browser with the file system. 