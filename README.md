# Workspace Switch Bubble

In compact mode, when the sidebar is hidden, switching workspaces (keyboard shortcut or trackpad swipe) briefly shows a small bubble in the lower-left corner with your workspace icons, styled like the link-hover status bubble. The workspace you are switching to is shown in full color on a highlighted background; the others are monochrome.

If the sidebar is on the right, the bubble appears in the lower-right corner.

## Preferences

| Preference | Default | What it does |
| --- | --- | --- |
| `mod.wsbubble.hold` | `700ms` | How long the bubble stays after the switch animation ends |
| `mod.wsbubble.active_bg` | accent tint | Background color of the target workspace icon |

## Notes

- CSS only. It reuses Zen's own workspace button, so the icons, order and active state always match the sidebar.
- The bubble only appears while the sidebar is hidden. If the sidebar is open, or a popup or empty tab forces it open, nothing changes.
