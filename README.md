# Keyboard scrolling in PostHog AI chat

**Passed in Chromium.** After a click on text or blank space, Down moved the chat 40 px and Up returned it to the starting position. Neither action required Tab.

[PostHog PR #150430](https://github.com/PostHog/posthog/pull/150430) · 13 December 2026 · Base `91bf421c3` · Branch `fix-ai-chat-keyboard-scroll-focus`

## What changed

Before the fix, clicking an assistant paragraph focused the outer `<main>`. The conversation scrolled in an inner pane. Giving that pane `tabIndex={-1}` lets it take click focus without adding a Tab stop.

| Run and target | Focus | Start | First key | Second key |
| --- | --- | ---: | ---: | ---: |
| Before · Reply | Outer page | 2,126 px | Down · 2,126 px | Up · 2,126 px |
| Repeat · Same reply | Chat pane | 2,126 px | Down · 2,166 px | Up · 2,126 px |
| Repeat · Blank margin | Chat pane | 2,126 px | Down · 2,166 px | Up · 2,126 px |
| First fixed run · Reply | Chat pane | 2,090 px | Down · 2,130 px | Up · 2,090 px |
| First fixed run · Blank margin | Chat pane | 2,090 px | Up · 2,050 px | Down · 2,090 px |
| First fixed run · Link after Tab | Link | 0 px | Down · 40 px | Up · 0 px |
| Repeat · Unsent draft | Composer | Caret 13 | Up · Caret 0 | Down · Caret 13 |

The baseline only tested the text click and Tab workaround. The fixed runs also checked blank space and draft editing. The outer page stayed at 0 px during the fixed click tests. These distances describe the observed browser behavior.

## How to reproduce

1. Open a long conversation in full-page PostHog AI. Scroll away from both ends.
2. Click plain assistant text. Press Down and Up without pressing Tab. Check whether the text moves and returns.
3. Click the composer, then blank space alongside a message. Repeat both arrow keys.
4. Press Tab to reach a link inside the chat and try the arrows. Then edit a draft and check that the arrows move the caret. Clear the draft without sending it.

Codex used a signed-in local session with 16 synthetic questions and 16 replies. The baseline and first fixed run used the same tab. The repeat used a new tab in that session after a backend restart. The browser captured all 48 full 1280 × 720 viewports with `tab.screenshot({fullPage:false})`. The step logs record focus, `scrollTop` and the caret position when available. Times are UTC.

## Before the fix

Two Tab presses reached a link in the conversation and restored scrolling. Step 6 caught a repaint. The following two frames show the messages.

[Step measurements](before/steps.json) · [Server trace](before/server.json)

<details>
<summary>View all 8 screenshots and measurements</summary>

**01 · Before click** · 20:13:51.365 UTC · Reply box · Scroll 2,126 / 2,846 px

The reply box had focus. The conversation had room to scroll in either direction.

![01 · Before click](before/01-before-click.jpg)

**02 · Clicked response** · 20:13:56.850 UTC · Outer main · Scroll 2,126 / 2,846 px

Clicking the plain text in week 12 focused the outer main element.

![02 · Clicked response](before/02-clicked-response.jpg)

**03 · Down** · 20:13:57.413 UTC · Outer main · Scroll 2,126 / 2,846 px

Down left the same text in place.

![03 · Down](before/03-down.jpg)

**04 · Up** · 20:13:57.887 UTC · Outer main · Scroll 2,126 / 2,846 px

Up also left the same text in place.

![04 · Up](before/04-up.jpg)

**05 · Tab** · 20:13:58.345 UTC · Button · Scroll 2,126 / 2,846 px

The first Tab reached the Copy link button in the header.

![05 · Tab](before/05-tab.jpg)

**06 · Tab** · 20:13:58.849 UTC · Link · Scroll 0 / 2,688 px

Tab reached a link in the chat. The screenshot caught a repaint.

![06 · Tab](before/06-tab.jpg)

**07 · Down** · 20:14:02.769 UTC · Link · Scroll 40 / 2,688 px

With the link focused, Down scrolled the chat by 40 px.

![07 · Down](before/07-down.jpg)

**08 · Up** · 20:14:03.280 UTC · Link · Scroll 0 / 2,688 px

Up returned the conversation to the top.

![08 · Up](before/08-up.jpg)

</details>

## First fixed run

Django started on master, so the debug bar still shows that branch. The reloaded frontend had the fix. The chat pane exposed `tabindex="-1"`. Step 17 has an earlier timestamp than step 16. The log keeps both original timestamps.

[Step measurements](after/steps.json) · [Server trace](after/server.json)

<details>
<summary>View all 18 screenshots and measurements</summary>

**01 · Initial view** · 20:20:54.711 UTC · Link · Scroll 0 / 2,688 px

The existing local session shows the saved conversation before reloading.

![01 · Initial view](after/01-initial-view.jpg)

**02 · Reloaded** · 20:21:03.531 UTC · Reply box · Scroll 2,782 / 2,818 px · Caret 0

The signed-in local app loaded the reading club conversation and its reply box.

![02 · Reloaded](after/02-reloaded.jpg)

**03 · Middle of thread** · 20:21:13.647 UTC · Reply box · Scroll 2,090 / 2,846 px · Caret 0

The wheel moved the conversation away from both boundaries.

![03 · Middle of thread](after/03-middle-of-thread.jpg)

**04 · Click text** · 20:21:19.963 UTC · Chat pane · Scroll 2,090 / 2,846 px

Clicking the assistant paragraph at 448, 203 focused the message pane.

![04 · Click text](after/04-click-text.jpg)

**05 · Text Down** · 20:21:20.437 UTC · Chat pane · Scroll 2,130 / 2,846 px

Codex pressed Down once without changing focus.

![05 · Text Down](after/05-text-down.jpg)

**06 · Text Up** · 20:21:20.884 UTC · Chat pane · Scroll 2,090 / 2,846 px

Codex pressed Up once without changing focus.

![06 · Text Up](after/06-text-up.jpg)

**07 · Reset focus** · 20:21:34.942 UTC · Reply box · Scroll 2,090 / 2,846 px · Caret 0

Clicking the empty reply box gave the editor focus.

![07 · Reset focus](after/07-reset-focus.jpg)

**08 · Click space** · 20:21:35.496 UTC · Chat pane · Scroll 2,090 / 2,846 px

Codex clicked the blank left margin of the conversation at 240, 215.

![08 · Click space](after/08-click-space.jpg)

**09 · Space Up** · 20:21:35.942 UTC · Chat pane · Scroll 2,050 / 2,846 px

Codex pressed Up once without changing focus.

![09 · Space Up](after/09-space-up.jpg)

**10 · Space Down** · 20:21:36.423 UTC · Chat pane · Scroll 2,090 / 2,846 px

Codex pressed Down once without changing focus.

![10 · Space Down](after/10-space-down.jpg)

**11 · Tab** · 20:21:37.060 UTC · Link · Scroll 0 / 2,688 px

Codex pressed Tab from the message pane to reach the next control.

![11 · Tab](after/11-tab.jpg)

**12 · Link Down** · 20:21:42.949 UTC · Link · Scroll 40 / 2,688 px

Codex pressed Down once without changing focus.

![12 · Link Down](after/12-link-down.jpg)

**13 · Link Up** · 20:21:43.456 UTC · Link · Scroll 0 / 2,688 px

Codex pressed Up once without changing focus.

![13 · Link Up](after/13-link-up.jpg)

**14 · Composer focus** · 20:21:44.094 UTC · Reply box · Scroll 0 / 2,688 px · Caret 0

Codex clicked the empty reply box again.

![14 · Composer focus](after/14-composer-focus.jpg)

**15 · Unsent draft** · 20:21:44.844 UTC · Reply box · Scroll 0 / 2,688 px · Caret 13

Codex typed a temporary draft without submitting it.

![15 · Unsent draft](after/15-unsent-draft.jpg)

**16 · Draft Up** · 20:21:45.383 UTC · Reply box · Scroll 0 / 2,688 px · Caret 0

Codex pressed Up once without changing focus.

![16 · Draft Up](after/16-draft-up.jpg)

**17 · Draft Down** · 20:21:44.041 UTC · Reply box · Scroll 0 / 2,688 px · Caret 13

Down returned the caret to the end. This timestamp precedes the previous step.

![17 · Draft Down](after/17-draft-down.jpg)

**18 · Cleared draft** · 20:21:49.777 UTC · Reply box · Scroll 0 / 2,688 px · Caret 0

Codex removed the temporary draft. The reply box is empty again.

![18 · Cleared draft](after/18-cleared-draft.jpg)

</details>

## Repeat on the fix branch

A development reload interrupted steps 3 through 5. Those frames are inconclusive. Steps 6 through 22 show the successful repeat with timestamps in order. The text click matched the baseline at (448, 371). The blank margin click was at (240, 215). With a link focused, the browser sampled the chat position at 0, 38 and 0 px. The composer retained focus during editing. Codex cleared the draft without sending it.

[Step measurements](repeat/steps.json) · [Server trace](repeat/server.json)

<details>
<summary>View all 22 screenshots and measurements</summary>

**01 · Chat loaded** · 20:27:28.061 UTC · Reply box · Scroll 2,818 / 2,818 px · Caret 0

The signed-in browser opened the same local conversation on the fix branch.

![01 · Chat loaded](repeat/01-chat-loaded.jpg)

**02 · Scroll up** · 20:27:37.212 UTC · Reply box · Scroll 2,126 / 2,846 px · Caret 0

The mouse wheel moved the conversation away from its lower limit.

![02 · Scroll up](repeat/02-scroll-up.jpg)

**03 · Inconclusive · Click text** · 20:27:43.777 UTC · No chat measurements

The app was reloading. This frame cannot establish focus or movement.

![03 · Inconclusive · Click text](repeat/03-click-text.jpg)

**04 · Inconclusive · Text down** · 20:27:44.165 UTC · No chat measurements

The app was reloading. This frame cannot establish focus or movement.

![04 · Inconclusive · Text down](repeat/04-text-down.jpg)

**05 · Inconclusive · Text up** · 20:27:44.603 UTC · No chat measurements

The app was reloading. This frame cannot establish focus or movement.

![05 · Inconclusive · Text up](repeat/05-text-up.jpg)

**06 · Reloaded chat** · 20:28:04.700 UTC · Reply box · Scroll 2,818 / 2,818 px · Caret 0

The conversation returned after a development reload. The previous three captures are inconclusive.

![06 · Reloaded chat](repeat/06-reloaded-chat.jpg)

**07 · Position chat** · 20:28:05.318 UTC · Reply box · Scroll 2,126 / 2,846 px · Caret 0

The chat has room to scroll in both directions.

![07 · Position chat](repeat/07-position-chat.jpg)

**08 · Assistant paragraph** · 20:28:12.668 UTC · Chat pane · Scroll 2,126 / 2,846 px

Codex clicked the same paragraph at (448, 371) as on master.

![08 · Assistant paragraph](repeat/08-assistant-paragraph.jpg)

**09 · Paragraph down** · 20:28:13.137 UTC · Chat pane · Scroll 2,166 / 2,846 px

Codex pressed Down without pressing Tab.

![09 · Paragraph down](repeat/09-paragraph-down.jpg)

**10 · Paragraph up** · 20:28:13.554 UTC · Chat pane · Scroll 2,126 / 2,846 px

Codex pressed Up without pressing Tab.

![10 · Paragraph up](repeat/10-paragraph-up.jpg)

**11 · Focus composer** · 20:28:14.108 UTC · Reply box · Scroll 2,126 / 2,846 px · Caret 0

Codex clicked the composer to reset focus.

![11 · Focus composer](repeat/11-focus-composer.jpg)

**12 · Blank space** · 20:28:14.685 UTC · Chat pane · Scroll 2,126 / 2,846 px

Codex clicked empty space inside the chat at (240, 215).

![12 · Blank space](repeat/12-blank-space.jpg)

**13 · Space down** · 20:28:15.140 UTC · Chat pane · Scroll 2,166 / 2,846 px

Codex pressed Down without pressing Tab.

![13 · Space down](repeat/13-space-down.jpg)

**14 · Space up** · 20:28:15.618 UTC · Chat pane · Scroll 2,126 / 2,846 px

Codex pressed Up without pressing Tab.

![14 · Space up](repeat/14-space-up.jpg)

**15 · Tab** · 20:28:21.688 UTC · Link · Scroll 0 / 2,688 px

Codex pressed Tab to reach the next interactive element.

![15 · Tab](repeat/15-tab.jpg)

**16 · Link down** · 20:28:22.117 UTC · Link · Scroll 38 / 2,688 px

Codex pressed Down with the link focused.

![16 · Link down](repeat/16-link-down.jpg)

**17 · Link up** · 20:28:22.638 UTC · Link · Scroll 0 / 2,688 px

Codex pressed Up with the link focused.

![17 · Link up](repeat/17-link-up.jpg)

**18 · Empty composer** · 20:28:23.291 UTC · Reply box · Scroll 0 / 2,688 px · Caret 0

Codex returned to the composer.

![18 · Empty composer](repeat/18-empty-composer.jpg)

**19 · Draft** · 20:28:23.941 UTC · Reply box · Scroll 0 / 2,688 px · Caret 13

Codex entered a temporary draft.

![19 · Draft](repeat/19-draft.jpg)

**20 · Caret up** · 20:28:24.424 UTC · Reply box · Scroll 0 / 2,688 px · Caret 0

Codex pressed Up in the draft.

![20 · Caret up](repeat/20-caret-up.jpg)

**21 · Caret down** · 20:28:24.933 UTC · Reply box · Scroll 0 / 2,688 px · Caret 13

Codex pressed Down in the draft.

![21 · Caret down](repeat/21-caret-down.jpg)

**22 · Clear draft** · 20:28:25.601 UTC · Reply box · Scroll 0 / 2,688 px · Caret 0

Codex cleared the draft without sending it.

![22 · Clear draft](repeat/22-clear-draft.jpg)

</details>

## Requests and limits

The local Caddy proxy recorded requests for the page and the conversation. The browser did not expose network payloads or correlation IDs. The traces match the route and UTC window. They establish successful page and conversation loads. The DOM measurements establish focus and scrolling.

The traces retain the 502 responses around development restarts, including a command-line probe at 20:11:11 UTC. The measured interactions followed successful loads. Focus and scrolling are browser state, so no database comparison applies. The public logs omit hostnames, local paths and project and conversation identifiers.

## Other checks

The two focused Jest suites passed. The component test checks the rendered attribute. The browser run tests native scrolling. Frontend TypeScript, lint and formatting checks also passed.

```sh
cd frontend
pnpm exec jest --runInBand --runTestsByPath src/scenes/max/components/AiFirstMaxInstance.test.tsx src/scenes/max/maxScene.test.tsx --forceExit
```

The browser run used the Lemon composer. It did not exercise Quill, Firefox, Safari or live streaming.
