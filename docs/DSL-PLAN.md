# ThreadFlow Development Plan

## PHASE 1: Core Infrastructure & DSL Foundation
**Duration:** 2-3 weeks  
**Objective:** Build the DSL parser, block rendering system, and basic data structures.

**Specification for Developers:**

1. **Project Setup:**
   - Initialize a Vite + React + TypeScript project
   - Set up basic styling with CSS modules (no UI framework)
   - Configure TypeScript with strict type checking
   - Set up state management (Zustand recommended for simplicity)

2. **DSL Parser & Block System:**
   - Create a DSL parser that converts DSL strings to block objects
   - Define TypeScript interfaces for all block types
   - Implement a `BlockRenderer` component that takes a DSL string and renders appropriate React components
   - Create a simple text editor that can output DSL strings (for testing)

3. **Basic Block Types (Priority Order):**
   - `@text`: Simple text display/editable block
   - `@markdown`: Markdown rendering block (read-only initially)
   - `@input`: Single-line text input
   - `@textarea`: Multi-line text input
   - `@div`: Container block (nested blocks)

4. **Data Storage:**
   - Implement IndexedDB for local storage
   - Define schema for threads, blocks, and messages
   - Create CRUD operations for basic thread management

5. **Minimal UI:**
   - Single panel that displays a thread
   - Each block renders with basic styling (box, header)
   - No sidebar, tabs, or navigation yet
   - Simple `[REFRESH]` button at bottom

**Deliverable:** A working DSL playground where you can:
- Write DSL and see it rendered
- Edit text blocks directly
- Click refresh to see placeholder response
- Save/load simple threads from IndexedDB

---

## PHASE 2: Thread System & Core Interaction
**Duration:** 2-3 weeks  
**Objective:** Implement the complete thread system with block interactions, state management, and AI integration.

**Specification for Developers:**

1. **Thread State Management:**
   - Implement Zustand stores for thread state, block state, and UI state
   - Create a `useThread` hook for thread operations
   - Implement block ordering and movement logic
   - Add block selection/hover states

2. **Interactive Blocks:**
   - Implement the button bar system (`[+][o][↕][↑][↓]`)
   - Make text blocks fully editable (auto-save on blur)
   - Add new block insertion functionality
   - Implement block deletion
   - Create block type switching menu

3. **AI Integration System:**
   - Create a plugin system for AI providers (OpenAI, Anthropic, etc.)
   - Implement DSL-to-prompt conversion
   - Build the refresh workflow:
     - Gather all blocks from current thread
     - Convert to DSL string
     - Send to AI with instructions
     - Parse AI response back into new blocks
     - Append new blocks to thread

4. **Basic Thread Navigation:**
   - Add sidebar toggle for `[THREADS]` view
   - List active/recent threads
   - Implement thread creation/opening
   - Add simple thread search/filter

**Deliverable:** A functional thread editor where you can:
- Create new threads with various block types
- Interact with blocks (edit, move, add, delete)
- Click refresh to get AI-generated blocks
- Save and switch between multiple threads
- See a basic threads list in sidebar

---

## PHASE 3: UI Framework & Navigation
**Duration:** 2 weeks  
**Objective:** Build the complete UI layout with tabs, sidebar views, and navigation.

**Specification for Developers:**

1. **Main Layout Components:**
   - Implement the title bar with window controls
   - Build the tab bar system (single active tab)
   - Create the sidebar with `[VAULT][CHATS][THREADS]` toggle
   - Implement responsive sidebar resizing

2. **Three Sidebar Views:**
   - **THREADS view:** Navigation panel with thread hierarchy
   - **VAULT view:** Placeholder file browser
   - **CHATS view:** Placeholder chat list

3. **Tab Management:**
   - Implement tab creation (`[+]` button)
   - Tab switching logic
   - Tab close functionality
   - Tab state persistence

4. **Thread Navigation Panel:**
   - Create the expandable block hierarchy view
   - Implement subthread indicators (`[#]` badges)
   - Add "current location" tracking
   - Navigation between threads via the panel

5. **Settings System:**
   - Create settings modal
   - Implement AI provider configuration
   - Add basic appearance settings

**Deliverable:** Complete application shell with:
- Working tab system (threads only)
- Functional sidebar with three views
- Thread navigation panel
- Settings configuration
- All core UI components styled

---

## PHASE 4: Subthread System & Advanced Blocks
**Duration:** 3 weeks  
**Objective:** Implement subthreads and additional block types with full interactivity.

**Specification for Developers:**

1. **Subthread Architecture:**
   - Define data structure for subthread relationships
   - Implement subthread creation from any block
   - Build the subthread overlay/panel interface
   - Add navigation between subthreads
   - Implement branch tracking system

2. **Additional Block Types:**
   - `@select`: Dropdown selection
   - `@checkbox`: Multiple choice
   - `@number`: Numeric input
   - `@range`: Slider input
   - `@date`: Date picker
   - `@file`: File reference/linking

3. **Container Block Enhancements:**
   - Nested block rendering
   - Container collapse/expand
   - Drag-and-drop between containers
   - Container-specific actions menu

4. **Block Action System:**
   - Context menu (`[o]`) for each block type
   - Block conversion between types
   - Block duplication
   - Export block as standalone thread

5. **File System Integration:**
   - Implement File System Access API
   - Basic file reading/writing
   - File linking in `@file` blocks
   - Local vault directory management

**Deliverable:** Advanced thread system with:
- Working subthreads (create, navigate, edit)
- All block types implemented
- File linking functionality
- Container blocks with nesting
- Comprehensive block actions

---

## PHASE 5: Chat System & Message Branching
**Duration:** 2 weeks  
**Objective:** Implement the chat system with message branching and revision tracking.

**Specification for Developers:**

1. **Chat Data Model:**
   - Define chat, message, and revision schemas
   - Implement branching logic (common ancestor detection)
   - Create revision tracking system
   - Add message threading relationships

2. **Chat UI Components:**
   - Build chat message list component
   - Implement message branching visualization
   - Create revision switcher (`1/4` interface)
   - Add message editing with revision creation

3. **Chat Interaction:**
   - Message sending/receiving with AI
   - Branch creation from any message
   - Message editing with auto-revision
   - Navigation between chat branches

4. **Chat List Management:**
   - Chat creation/deletion
   - Chat search and filtering
   - Favorite chats system
   - Chat archiving

5. **AI Integration for Chats:**
   - Extend AI system for chat context
   - Implement conversation history management
   - Add chat-specific prompt templates

**Deliverable:** Functional chat system with:
- Message sending and receiving
- Branch creation and navigation
- Revision history and switching
- Chat list management
- Integration with existing AI system

---

## PHASE 6: File Management & Polish
**Duration:** 2 weeks  
**Objective:** Complete the vault system, add file operations, and polish the application.

**Specification for Developers:**

1. **Vault System:**
   - Full file browser with tree view
   - File operations (create, rename, delete)
   - File upload/download
   - Vault switching and management
   - File search and filtering

2. **Book/EPUB Support:**
   - Implement `@book` block type
   - EPUB parsing and TOC extraction
   - Book navigation interface
   - Chapter/bookmark management

3. **File Block Enhancements:**
   - File previews (text, markdown, images)
   - File editing within the app
   - Sync between file system and app state
   - File change detection and reloading

4. **Polish & Performance:**
   - Add animations (dithering effects, transitions)
   - Implement keyboard shortcuts
   - Add accessibility features
   - Optimize rendering performance
   - Add loading states and error boundaries

5. **Export/Import:**
   - Thread export to Markdown/PDF
   - Import from various formats
   - Data backup/restore
   - Settings export/import

6. **Testing & Documentation:**
   - Add comprehensive unit tests
   - Create user documentation (as a thread)
   - Build onboarding tutorial
   - Add error reporting system

**Deliverable:** Complete application with:
- Full file management system
- Book/EPUB support
- Polished UI with animations
- Keyboard shortcuts
- Export/import capabilities
- Comprehensive documentation

---

## Technical Stack Recommendations:

1. **Frontend Framework:** React 18+ with TypeScript
2. **Build Tool:** Vite
3. **State Management:** Zustand (simple) or Jotai (atomic)
4. **Styling:** CSS Modules with CSS Variables for theming
5. **DSL Parsing:** Custom parser or nearley.js for grammar
6. **Local Storage:** IndexedDB via idb or Dexie.js
7. **File Access:** File System Access API with fallback
8. **Markdown:** marked or remark/rehype ecosystem
9. **Date/Time:** date-fns
10. **Drag & Drop:** @dnd-kit
11. **Icons:** Lucide React (matches the aesthetic)

## Development Priorities:

1. **Keep it simple:** Each phase delivers working, testable software
2. **Type safety:** Use TypeScript extensively to prevent bugs
3. **Extensible architecture:** Make it easy to add new block types
4. **Performance:** Optimize for large threads with many blocks
5. **User experience:** Smooth interactions, immediate feedback
6. **Data integrity:** Robust saving and conflict resolution

## Success Metrics Each Phase:

1. Can render DSL and edit blocks
2. Can create threads and get AI responses
3. Can navigate between multiple threads
4. Can create and navigate subthreads
5. Can have branched conversations
6. Can manage files and export work

This phased approach ensures you always have a working application that grows in capability, while maintaining focus on the core thread-based interaction model that makes ThreadFlow unique.