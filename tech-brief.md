# Technical Brief: Chat Scroll UX Fixes

## Overview
This brief outlines the identified scroll UX issues in the Gemini Chat application and the technical implementation used to resolve them, ensuring a premium, responsive streaming chat experience.

## Identified UX Issues

### 1. The "Frozen" Stream (No Auto-Scroll)
**Problem:** When AI responses were streaming, the text grew taller than the viewport, but the chat list remained static. Users had to manually scroll down to see the latest generated text.
**Root Cause:** The `ChatAnimatedList` library's auto-scroll logic only triggers on *message insertion*. Since streaming updates an existing message's text content, the library didn't realize it needed to scroll.

### 2. The "Aggressive Scroll" (No Manual Override)
**Problem:** If naive auto-scroll was implemented, users would be unable to scroll up to read history while the AI was talking; the app would constantly "yank" them back to the bottom.
**Goal:** Auto-scroll should pause immediately when the user manually scrolls up.

### 3. The "Lost Resume" (No Auto-Scroll Recovery)
**Problem:** If a user scrolled up to check a previous message and then scrolled back down to the bottom, the auto-scroll wouldn't "re-attach" to the streaming content.
**Goal:** Auto-scroll should resume automatically when the user returns to the bottom of the list.

### 4. Sending While Scrolled Up
**Problem:** If a user sent a message while looking at chat history, the message appeared off-screen at the bottom, providing no visual confirmation of the sent action.
**Goal:** Sending a message should always force a scroll to the bottom.

---

## Technical Solution

### Implementation Strategy: Custom Scroll Manager
Instead of modifying the underlying library, I implemented a lifecycle-aware scroll manager within `GeminiChatScreen`.

#### 1. State Tracking
I introduced a `_userHasScrolled` flag and a `_isNearBottom` getter:
- **`_userHasScrolled`**: Set to `true` when a `ScrollDirection.forward` (upward) gesture is detected.
- **`_isNearBottom`**: A threshold check (150px) to determine if the user is effectively at the bottom of the list.

#### 2. Stream-Driven Updates
I registered a listener on the `GeminiStreamManager`. Every time a new text chunk arrives:
- The listener checks `_userHasScrolled`.
- If `false` (meaning the user wants to follow the conversation), it schedules a `WidgetsBinding.instance.addPostFrameCallback`.
- After the frame renders the new text height, `_scrollController.animateTo` smoothly keeps the newest content in view.

#### 3. Notification Hub
Used `NotificationListener<ScrollNotification>` to intercept user gestures:
- **UserScrollNotification**: Detects the *intent* to scroll up (triggers `_userHasScrolled = true`).
- **ScrollUpdateNotification**: Detects when the user reaches the bottom (resets `_userHasScrolled = false`).

#### 4. The "Force Bottom" on Send
Updated `_handleMessageSend` to:
1. Explicitly reset `_userHasScrolled` to `false`.
2. Immediate post-frame scroll to ensure the user's message and the resulting AI response are immediately visible.

## Verification
- **Scenario 1:** Auto-scrolls smoothly during long generated essays.
- **Scenario 2:** Manual scroll-up successfully pauses the auto-scroll.
- **Scenario 3:** Scrolling back down during an active stream re-engages the auto-scroll.
- **Scenario 4:** Sending a new message while scrolled up correctly yanks the view to the bottom.
