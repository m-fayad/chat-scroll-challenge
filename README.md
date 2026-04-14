# Chat Auto-Scroll Challenge

## Setup

1. Get a free Gemini API key from [ai.google.dev](https://ai.google.dev)
2. Run `flutter pub get`
3. Run `flutter run` (web, macOS, or any platform)
4. Enter your API key and start chatting

## Your Task

This app has scroll UX issues. Compare it against the reference implementation and fix them.

**Reference:** https://iman-admin.github.io/chat-scroll-demo/

Test these scenarios in the reference demo before you start coding. Start by sending a message that produces a long response to fill the screen (e.g. _"Write a detailed essay about the history of the internet"_). If the response is too short, send another one.

1. Send a message and let the response stream in.
2. While a response is streaming, scroll up manually.
3. While scrolled up, send a new message.
4. While a response is streaming, scroll back down to the bottom.

## Your solution will be scored primarily on how closely it matches the reference. You are free to use any AI tools you'd like.

## How to Submit

1. Clone this repo into a **private** repository on your own GitHub account.
2. Implement your solution.
3. Deploy your solution to the web.
4. Update this README with:
   - The UX issues you identified and fixed.
   - Your deployed URL.
   - Include screen recordings for all five scenarios and the deployed URL below.
5. Add **IMan-admin** as a collaborator to your private repo.
6. Send us the link to your repo.

---

## Submission Summary: Identified & Fixed Issues

I have identified and resolved the following key UX issues to bring the app's behavior in line with the reference demo:

### 1. Missing Auto-Scroll during Streaming

- **Issue:** The `ChatAnimatedList` only scrolled on message insertion. Since streaming updates an existing message's text, the view remained static as the AI spoke.
- **Fix:** Registered a listener on `GeminiStreamManager` that triggers a smooth scroll to the bottom on every text chunk update, provided the user isn't manually scrolling.

### 2. Lack of Manual Scroll Override

- **Issue:** Without manual override, any attempt to scroll up would be interrupted by the next incoming text chunk "yanking" the user back to the bottom.
- **Fix:** Implemented a `NotificationListener` to detect `UserScrollNotification`. Scrolling up sets a flag `_userHasScrolled`, which pauses all auto-scroll activities to allow the user to read history.

### 3. Missing Auto-Scroll Resumption

- **Issue:** Once a user scrolled back to the bottom after pausing, the app wouldn't start following the stream again.
- **Fix:** Added a threshold check (`_isNearBottom`). When the user scrolls back to the bottom, the `_userHasScrolled` flag is reset, and auto-scroll automatically re-attaches to the active stream.

### 4. Sending Messages while Scrolled Up

- **Issue:** Sending a message while looking at chat history left the new message hidden off-screen.
- **Fix:** Updated the send handler to reset the scroll state and force an animated scroll to the bottom, providing immediate visual feedback of the user's action.

For a deep dive into the implementation details, please see the [Technical Brief](tech-brief.md).

## Required Links to Add Before Submitting

### Deployed URL

Replace the placeholder below with your live deployed app URL.

[Live Demo - Replace with your deployed URL](https://your-deployed-url.com)

### Screen Recordings

- **Scenario 1 (Basic Auto-Scroll):** [Watch Recording](https://drive.google.com/file/d/1hFg07bNCorYXukGk1drsCDBJEFPmnIXJ/view?usp=sharing)
- **Scenario 2 (Pause on Manual Scroll):** [Watch Recording](https://drive.google.com/file/d/13DfPgFNhCfM9k0-cv-8yW1GForpdFXbq/view?usp=sharing)
- **Scenario 3 (Send While Scrolled Up):** [Watch Recording](https://drive.google.com/file/d/1B7EyrexTBnLHQN2WY0nadUggSkNoCC53/view?usp=sharing)
- **Scenario 4 (Resume Auto-Scroll After Scroll Down):** [Watch Recording](https://drive.google.com/file/d/1KPD44qxbbcNq_8F6WclgXc27m8f0oPV-/view?usp=sharing)

- ### Contact Me

[Email](mailto:mohammed.yuossry@gmail.com)
