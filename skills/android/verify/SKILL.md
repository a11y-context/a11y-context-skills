---
name: a11y-context-android-verify
description: Verify what an Android screen reader actually exposes and speaks, on a connected device or emulator. Use when checking an accessibility fix, reproducing a reported TalkBack or VoiceView bug, or when an announcement is wrong, missing, duplicated, or out of order, or a role, state, heading, or position is not read. Covers Jetpack Compose and View/XML, on phones, tablets, Android TV, Google TV, and Fire TV. Do not use for writing UI code; the a11y-context-android-compose-* skills cover that.
user-invocable: true
allowed-tools: Bash(adb:*) Read
---

# A11y Context — Android Screen Reader Verification

## Purpose

Confirm on a real device or emulator what an accessibility service receives and says, instead of predicting it from source. Reading code tells you what the app asks for. Only the device tells you what the platform and the screen reader do with it, and the two often differ.

This skill's own files, such as `decisions-protocol.md`, are in the folder that contains this `SKILL.md`, and every path to one of them below is relative to that folder. In Claude Code, that folder is `${CLAUDE_SKILL_DIR}`.

This skill verifies; it does not change code. When the result calls for a fix, write it with the authoring skill for the stack, which follows `decisions-protocol.md`: an `a11y-context-android-compose-*` skill for Compose on phones and tablets, and an `a11y-context-android-compose-tv-*` skill, where installed, for Compose on a TV. View/XML has no authoring skill; report the finding and follow the codebase's existing conventions.

---

## Safety — before any command

Some commands interfere with a running screen reader. A person may be listening to the device while you work, so these rules hold even when the command looks read-only.

- **Never run `adb shell uiautomator events`** while a screen reader is on. It can kill the screen reader service, which then has to be re-enabled by hand in Settings.
- **Do not run `uiautomator dump` while someone is checking speech.** The dump suspends the screen reader while it runs, and the reader can come back with focus reset or stop speaking until it is restarted. Ask before dumping on a device a person is using, and never dump in the middle of a speech check.
- **Do not change device settings without asking**: enabling or disabling a screen reader, its log level, animation scales, font scale, or display size.
- **Do not install, clear data, or force-stop the app without asking.** Each one resets the state the person is testing.

---

## Step 1 — Identify the device and the reader

Run these and record the results. Every later finding depends on them.

```bash
adb devices -l
adb shell getprop ro.build.version.sdk
adb shell getprop ro.product.manufacturer
adb shell pm has-feature android.software.leanback
adb shell settings get secure enabled_accessibility_services
```

- `pm has-feature android.software.leanback` returning `true` means a TV. Amazon as the manufacturer of a TV means Fire TV. An Amazon device that is not a TV is a Fire tablet, where VoiceView is driven by touch and the reader table below does not apply.
- In `enabled_accessibility_services`, a package containing `talkback` is TalkBack (phone and Google TV builds both). `com.amazon.logan` is Amazon VoiceView.
- If more than one device is attached, pass `-s <serial>` to every command.

Then set your expectations by reader, because the same app code is spoken differently:

| | TalkBack (phone, tablet) | TalkBack (Google TV) | VoiceView (Fire TV) |
|---|---|---|---|
| Moves by | Swipe gestures; accessibility focus is separate from input focus | D-pad input focus | D-pad input focus |
| Reaches non-focusable text and headings | Yes | No | No |
| Writes speech to logcat | Yes, at VERBOSE (Step 3) | Yes, at VERBOSE (Step 3) | No; only a per-utterance line from the speech engine (Step 3) |
| Reads `stateDescription` | Yes | Yes | Not below API 30; untested on API 30+ |
| Reads `paneTitle` | Yes | Yes | No |
| Says the role of a merged node that still has children | Yes | Yes | No, and drops the activation hint too |

On a TV, a node that cannot take input focus is never landed on, so a heading, a hidden heading, or a text panel cannot be verified by focusing it there. Verify the label of the focusable item that is meant to carry that information instead.

---

## Step 2 — Check the tree

The view hierarchy dump shows each node as accessibility services receive it. Use it to check structure; do not use it to check speech.

```bash
adb shell rm -f /sdcard/a11y.xml
adb shell uiautomator dump /sdcard/a11y.xml
adb pull /sdcard/a11y.xml "${TMPDIR:-/tmp}/a11y.xml"
```

- Delete the old file first. A failed dump leaves the previous file in place, and pulling it gives you a stale tree that looks valid.
- With a screen reader on, the dump sometimes fails with `null root node returned by UiTestAutomationBridge`, most often right after a key event. Wait a second and retry.

What to read on each node:

- `class` — the widget class services receive. Compose maps a `Role` to a class name, such as `Role.Button` to `android.widget.Button`, only when the node has no merged children; a merged node with children shows `android.view.View` even when it has a role. TalkBack still says that role and VoiceView does not (Step 1), so `android.view.View` alone does not mean the role is missing. Confirm with the speech log.
- `content-desc` and `text` — the label. If both are set on a merged node, the reader says both.
- `clickable`, `focusable`, `focused` — whether the node can be activated and reached. A node meant to be activated that shows `clickable="false"` has no click action, often because `clearAndSetSemantics` sits before `clickable` in the modifier chain and wiped it.
- `bounds` — a node with zero width or zero height cannot take accessibility focus, however correct its label is.

What the dump does not show: `stateDescription`, headings, collection and item positions, custom actions, live regions, and pane titles. Confirm those from speech in Step 3.

A phone screen reader can hide a missing click action by falling back to a simulated tap, so a control that works by double-tap can still have no `ACTION_CLICK`. The dump, not the speech, shows that.

---

## Step 3 — Check the speech

### TalkBack

Ask the person to turn on TalkBack's verbose log, unless they already have: TalkBack → Settings → Advanced settings → Developer settings → Log output level → VERBOSE. The path is the same on the Google TV build.

Then capture one interaction at a time:

```bash
adb logcat -c
# perform exactly one interaction (Step 4)
adb logcat -d | grep -E "action=SPEAK|AutoScroll|TYPE_VIEW_SCROLLED|TYPE_VIEW_FOCUSED|TYPE_VIEW_ACCESSIBILITY_FOCUSED"
```

- The `action=SPEAK text="…"` line is the full utterance, including any group prefix, the position, and the role suffix. This is what the person heard.
- The usage hint ("Double-tap to activate", or "Press select to activate" on a TV) arrives as a separate `action=SPEAK hint=` line.
- Do not look for the label in event-queue or mapper lines. They carry only the event type and class, and for Compose nodes the event's text is empty.
- `AutoScroll` lines with a failure, and no `TYPE_VIEW_SCROLLED` after a scroll, explain heading or item navigation that stops with "No next heading" or skips content.
- Clear the log before every interaction. Speech from the previous focus is easy to mistake for the current one.

### VoiceView

VoiceView does not log what it speaks. On Fire OS 6 (API 25) at default settings, the VoiceView process (`com.amazon.logan`) writes nothing to logcat during navigation, even at VERBOSE. Fire OS 7 and 8 have not been checked.

The speech engine does log that it spoke, without the text. Each utterance produces one line from the engine, which on Fire TV is IVONA:

```bash
adb logcat -c
# perform exactly one interaction (Step 4)
adb logcat -d | grep 'onSynthesizeText ('
```

Use the count of these lines and their timestamps to detect repeated, extra, or interrupted speech. They cannot tell you what was said.

For the words, ask the person to listen and report the utterance word for word, and use the dump from Step 2 to confirm the label VoiceView is reading from. When a label is correct in the dump and wrong in VoiceView's speech, check the reader differences in Step 1 before suspecting the app.

---

## Step 4 — Drive the interaction

- **D-pad and keyboard** (TV, or a phone with a hardware keyboard): `adb shell input keyevent` works with a screen reader on, because the reader follows input focus.

  ```bash
  adb shell input keyevent KEYCODE_DPAD_DOWN   # also _UP, _LEFT, _RIGHT, _CENTER
  adb shell input keyevent KEYCODE_BACK
  adb shell input keyevent KEYCODE_TAB
  ```

- **Phone gestures:** `adb shell input swipe` and `input tap` bypass TalkBack's gesture detection. They move the app, not the TalkBack cursor, so they cannot reproduce swipe-to-next-item or double-tap. Ask the person to perform the gesture while you clear and capture logcat around it.

- **Timing bugs** — initial focus landing on the wrong node, focus jumping back, an announcement cut off: one capture rarely shows the order. Ask the developer to add temporary logging under a single tag at the points involved (composition, focus request, focus change, data arrival) and rebuild, then read the timeline with `adb logcat -d -s <TAG>`. The logging comes out before the fix is reviewed.

---

## Step 5 — Diagnose what you found

- **An extra or doubled phrase usually comes from a different node.** Look for a non-focusable element that restates the focused item, such as a detail panel that updates as focus moves, or a live region. It is re-read whenever its text changes. Find it in the dump by searching for the duplicated words.
- **The shape of the utterance identifies the component.** Its order of fields, position phrase, and role suffix point to the composable or layout that built it faster than tracing the call graph does.
- **A role or hint heard on one reader and not another** on a merged node: check that the node is childless in the dump (`class` is the role's widget class).
- **State heard on a phone and not on Fire TV**: the state is in `stateDescription`. VoiceView needs it in the label.
- **Focus lands on Back or the first item after opening a screen**: after a window change, TalkBack can drop the app's focus request and choose the first focusable node itself. Capture the `TYPE_VIEW_ACCESSIBILITY_FOCUSED` events in order to see whether the request arrived before or after that.
- **Heading or item navigation stops early in a lazy list**: no `TYPE_VIEW_SCROLLED` after the scroll means the list's accessibility delegate is not reporting scrolls, often because its scroll state object was replaced while it was on screen.

---

## Report

State, for each behavior checked:

- The device, API level, and reader (and reader version if known).
- What was checked, and how: the dump, TalkBack's log, or the person listening. These are different evidence; do not present a dump result as a speech result.
- The exact utterance or node attributes observed, quoted.
- What was not verified, and why — for example, VoiceView speech that no one listened to, or a gesture no one performed.

If a check could not be run, say so. Do not report a behavior as verified from reading the code.
