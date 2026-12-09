---

id: "global_ruleset.baseline"
title: "TV Foundations"
toc_max_heading_level: 2
slug: "/compose-tv/foundations"
stack: "android/compose-tv"
rule_set: "baseline"
status: "beta"
summary: "Accessibility rules for Jetpack Compose UI on Android TV, Google TV, and Fire TV, where the screen reader follows D-pad focus. They say which phone Foundations still hold on a TV and replace the ones that do not."
cache_ttl_seconds: 86400
apply_policy:
  instruction: "Apply all MUST rules that match the current change scope. If the task does not touch a scope, do not introduce unrelated changes."
  scopes_in_order: ["screen", "layout", "component"]

---

# TV Foundations

The cross-cutting accessibility rules for Jetpack Compose code that runs on a TV: Android TV, Google TV, and Fire TV. A TV is driven by a remote, and its two screen readers, TalkBack on Android TV and Google TV and Amazon VoiceView on Fire TV, both move with D-pad input focus rather than with swipe gestures. That one difference changes which phone rules hold, so these rules start from the `android/compose` Foundations and say where a TV departs from them.

Code in a module that both the phone and the TV build use must be correct on both. Apply these rules where they add to the `android/compose` Foundations, and keep a phone requirement that does no harm on a TV, such as the touch target size. Where a TV rule contradicts a phone rule, as the state in the label does, decide per device at runtime, for example from the UI mode (`Configuration.UI_MODE_TYPE_TELEVISION`), rather than applying either rule to both builds.

Verification (audits, contrast measurement, on-device and human review) is a QA concern and lives in the QA layer, not here.

## Phone Foundations on a TV

```yaml
id: tv.phone-foundations
scope: [screen, layout, component]
```

### Must Haves
- Apply these `android/compose` Foundations rules unchanged: `global.native-first`, `global.merge-semantics`, `global.icon`, `global.semantic-color`, `global.use-of-color`, `global.text-scaling`, `global.motion`, `global.custom-control-semantics`, `global.traversal-order`, and `global.focus-management`.
- Apply `global.focus-states`, and expect its indicator to show at all times. A TV's input mode is always `InputMode.Keyboard`, and the focus indicator is the only way any user, sighted or not, knows where they are.
- Apply `global.focus-not-obscured` to D-pad movement as well: the item that receives focus scrolls fully into view, clear of any panel drawn over the content.
- Follow the TV rules below in place of `global.state-description`, `global.collection-semantics`, `global.headings`, `global.announcements`, and `global.screen-announcement` wherever they conflict. Each TV rule names what it replaces.

### Don'ts
- Do not apply `global.touch-target-size` as a requirement. Nothing on a TV is tapped.
- Do not rely on any behavior of TalkBack's swipe navigation, such as reading controls, heading granularity, or reaching text that cannot take focus. None of it exists when the reader follows D-pad focus.

## Focusable Content

```yaml
id: tv.focusable-content
scope: [layout, component]
```

### Must Haves
- Put everything a user needs to hear on a node that can take D-pad focus, or in the label of one. Both TV readers land only where input focus lands, so a node that cannot be focused is never read.
- When a non-focusable panel shows details of the focused item, such as a description or metadata area beside a row of tiles, carry those details in the focused item's own label and hide the panel with `Modifier.clearAndSetSemantics { hideFromAccessibility() }`.

### Don'ts
- Do not leave a non-focusable panel that restates the focused item in the accessibility tree. When its text changes with every focus move, the reader can speak it again on top of the focused item, and VoiceView in particular speaks changed on-screen text even without a live region.
- Do not make text focusable only so a reader can reach it. A focus stop that does nothing slows every D-pad user, sighted or not.

## Group Names

```yaml
id: tv.group-names
scope: [layout]
```

Replaces `global.headings` on a TV.

### Must Haves
- Announce the name of a section, a row, or a group of options as part of the label of the first item that receives focus when focus enters the group from outside it, in either direction: `"<Group name>, <item label>"`.
- Decide whether to add the prefix from where focus came from, not from the item's position. The item focus lands on first is the first item when coming from above and can be the last when coming from below.
- Drop the prefix while focus moves between items inside the group, so the name is read once per entry.

### Don'ts
- Do not rely on `Modifier.semantics { heading() }` to name a group on a TV. A heading that cannot take focus is never reached, and the readers offer no heading navigation driven by the D-pad.
- Do not add a hidden heading node to a TV layout. It is never read.

## State in the Label

```yaml
id: tv.state-in-label
scope: [component]
```

Replaces the `global.state-description` rule to keep state out of the name, and the `stateDescription` that `global.custom-control-semantics` asks of a toggle-like control.

### Must Haves
- Put a control's or an item's current state, such as selected, current, playing, or a progress amount in words, in its `contentDescription` or merged label, after the name: `"Subtitles, English, selected"`.

### Don'ts
- Do not move state out of the label into `stateDescription` on any surface that ships to Fire TV. VoiceView does not read `stateDescription` on Fire OS 6 and 7 (API 25 and 28), where Compose and AndroidX store it in a node extra that VoiceView never reads, so on those devices the state is silent.
- Do not say the state twice. When the label carries it, do not also set a `stateDescription` that TalkBack will append. A `selectable` or `toggleable` modifier placed before `clearAndSetSemantics` still reports its state, which TalkBack also appends after the label.

## Childless Roles

```yaml
id: tv.childless-roles
scope: [component]
```

Extends the `global.merge-semantics` rule on childless nodes.

### Must Haves
- Make every focusable tile or row that must announce a role childless, with `Modifier.clearAndSetSemantics { role = Role.Button; contentDescription = "..." }` placed after its `clickable` modifier, so the node keeps the click action `tv.activation` requires.
- Carry everything the tile draws, such as badges and status text, in that label, since clearing the children removes their text.

### Don'ts
- Do not treat a role heard on Google TV as proof that it works on Fire TV. TalkBack on Google TV says the role for a merged node that still has children; VoiceView says neither the role nor its "Press select to activate" hint for the same node.
- Do not place `clearAndSetSemantics` before `clickable` or `focusable` in the chain. It clears the semantics of every modifier after it, so the node loses its click action and its focusability, and neither reader can reach or activate it.

## Activation

```yaml
id: tv.activation
scope: [component]
```

### Must Haves
- Keep an `onClick` semantics action, through `Modifier.clickable`, `Modifier.combinedClickable`, or `Modifier.semantics { onClick(...) }`, on any focusable item that is activated with the D-pad center key.
- When D-pad keys are handled directly with `Modifier.onKeyEvent` or `Modifier.onPreviewKeyEvent`, add the same click action to the node as well. With TalkBack on, the center key is consumed by the reader, which sends the click action to the focused node instead of the key.

### Don'ts
- Do not implement activation with a key handler alone. The item works with the screen reader off and does nothing with it on.

## Position in Collections

```yaml
id: tv.collection-position
scope: [component]
```

Replaces the `global.collection-semantics` rule against hand-built positions, for items with long labels.

### Must Haves
- Put an item's position near the start of its label, after its name, when the label carries more than a name, such as metadata or a description: `"<Title>, 3 of 12. <metadata>. <description>"`. Readers append their own position and role after the whole label, and during fast D-pad movement the end of a long label is never reached.
- Phrase the position to match how the D-pad moves through the container. In a row, say `"N of M"`. In a grid, say the row and column, such as `"Row 2 of 5, Column 3"`, because a vertical D-pad press moves a whole line and keeps the column, so a single running index would jump by the row length on every press.
- When the label carries the position, remove the container's per-item `collectionItemInfo`, so the reader does not say the position a second time.
- Keep `collectionInfo` on the container, so the reader still says the collection's size when focus enters it.

### Don'ts
- Do not count items the user cannot reach, such as items a collapsed state hides or items that cannot take focus. Items scrolled out of view still count: in a row of twelve tiles, the third is `"3 of 12"` whichever tiles are on screen.

## Screen and Pane Names

```yaml
id: tv.pane-names
scope: [screen]
```

Replaces the `paneTitle` guidance in `global.screen-announcement` and `global.announcements`.

### Must Haves
- Name a screen or a pane that opens over another one in the label of the first item that receives focus in it: `"Audio and subtitles, English, selected"`.
- Move D-pad focus into the screen or pane when it opens, so its first item and that name are read.

### Don'ts
- Do not rely on `Modifier.semantics { paneTitle = "..." }` to name a TV surface. VoiceView does not read pane titles, and the pane-appeared event races the first focus announcement, so the title or the focused item is cut off or read twice.

## Focus Events After Scrolling

```yaml
id: tv.focus-after-scroll
scope: [layout]
```

### Must Haves
- When D-pad focus moves to an item that was entirely off screen before the move, such as the first tile of the next row below the screen edge, confirm on the following frames that the screen reader's focus followed it, and move accessibility focus to the item if it did not, by performing `AccessibilityNodeInfo.ACTION_ACCESSIBILITY_FOCUS` on the item's virtual node, whose id is its semantics node id, through the host view's `AccessibilityNodeProvider`. Compose has no public API that moves the screen reader's focus, and neither `FocusRequester` nor `Modifier.semantics { focused = true }` moves it. Compose UI 1.12 sends the focus event only for nodes that were present in the previous accessibility snapshot, and fully off-screen nodes are left out of it, so an item that scrolls in and takes focus in the same frame produces no focus event and TalkBack stays on the previous item.

### Don'ts
- Do not hide items that scroll out of view with `Modifier.clearAndSetSemantics { }` to avoid stale focus. Removing them from the tree makes every move back to them hit the same missing focus event.
- Do not wait a fixed delay before checking. Wait frame by frame until the item is in the accessibility tree.
