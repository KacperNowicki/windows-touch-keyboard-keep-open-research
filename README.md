# Windows Touch Keyboard Keep-Open Research

This repository documents a Windows accessibility issue and the current reverse-engineering findings around it.

The goal is to help find a safe, supported way to keep the modern Windows Touch Keyboard usable after hardware-keyboard-style input, especially for disabled users who depend on voice automation and on-screen keyboard access.

No screenshots, binaries, raw traces, private registry exports, license data, proprietary decompile dumps, or personal desktop details are included here.

## Why

The modern Windows Touch Keyboard can disappear after input that Windows treats like physical keyboard input.

This is a practical accessibility problem. A user may rely on software such as VoiceBot to press keys by voice, while also relying on the on-screen Touch Keyboard for visibility, fallback input, correction, or navigation. If every voice-triggered keypress causes the Touch Keyboard to disappear, the workflow becomes fragile and exhausting.

The research goal is not to patch Windows binaries. The goal is to identify one of:

- a documented or undocumented Registry setting,
- a supported API or policy,
- a safe runtime workaround,
- or enough technical evidence for Microsoft, accessibility engineers, or the wider community to provide a proper fix.

## What Was Found

VoiceBot can reproduce the issue through its own IPC command path.

The tested command shape was:

```json
{
  "ClassName": "Input",
  "MethodName": "SendKeys",
  "Parameters": ["5"],
  "IpcMode": 2
}
```

VoiceBot returned success and Notepad received the key. After that hardware-keyboard-style input, the modern Touch Keyboard disappeared.

VoiceBot reverse engineering showed that its keyboard delivery path uses Windows keyboard input APIs such as `SendInput`, scancode-style keyboard input, `MapVirtualKeyW`, and related fallback-style keyboard event paths.

A useful discovery was that Win32 window visibility is misleading for this UI. `TextInputHost.exe` can keep a large visible `Windows.UI.Core.CoreWindow` even after the actual Touch Keyboard content disappears. Screenshot or pixel-based confirmation is more reliable than checking whether the `TextInputHost` window exists.

No tested Registry value prevented the hide behavior.

## How It Was Tested

The repro flow was:

1. Open Notepad.
2. Focus the text editing area.
3. Show the modern Windows Touch Keyboard.
4. Call VoiceBot through its named-pipe IPC command path.
5. Send `Input.SendKeys("5")`.
6. Observe that Notepad receives `5`.
7. Observe that the modern Touch Keyboard disappears.

The relevant installed components inspected included:

- `TextInputHost.exe`
- `TabTip.exe`
- `tipskins.dll`
- `TextInput.dll`
- `InputApp.dll`
- `TouchKeyboardUX.dll`
- `HardwareKeyboardUX.dll`

Static/native string evidence of interest included:

- `Tipskins!CIPTipWnd::TryHide`
- `reason::tipinvocation_tryhide_called`
- `tryHideCalled`
- `InputCompanionSuggestionUIPage::IsHardwareKeyboardAttached check`
- `InputCompanionSuggestionUIPageTryHide`
- `IgnoreHideViewRequest`
- `HardwareKeyboardAvailabilityOverride`
- `reason::hide_by_policy`
- `reason::view_closed`
- `TouchKeyboardTapInvoke`
- `EnableDesktopModeAutoInvoke`

The native binaries import Registry and runtime-notification APIs, including Registry access and WNF-related functions. The evidence found so far points to runtime hide paths and show/auto-invoke policy, not to a discovered keep-open Registry gate.

## Registry Candidates Tested

The following candidates were tested temporarily under the current user hive and then restored or removed.

| Candidate | Path | Value | Result |
|---|---|---:|---|
| `TouchKeyboardTapInvoke` | `HKCU\Software\Microsoft\TabletTip\1.7` | `2` | Already set; did not prevent hide |
| `EnableDesktopModeAutoInvoke` | `HKCU\Software\Microsoft\TabletTip\1.7` | `1` | Did not prevent hide |
| `HardwareKeyboardAvailabilityOverride` | `HKCU\Software\Microsoft\TabletTip\1.7` | `0` | Did not prevent hide |
| `HardwareKeyboardAvailabilityOverride` | `HKCU\Software\Microsoft\TabletTip\1.7` | `1` | Did not prevent hide |
| `HardwareKeyboardAvailabilityOverride` | `HKCU\Software\Microsoft\Windows\CurrentVersion\TouchKeyboard` | `0` | Did not prevent hide |
| `IgnoreHideViewRequest` | `HKCU\Software\Microsoft\TabletTip\1.7` | `1` | Did not prevent hide |

These results suggest that the tested values either control other behavior, are not Registry-backed settings, or are internal property/event names rather than user-configurable gates.

## Update (November 2026): Root Cause Traced

Tested on Windows 11 Pro Insider build 26300, `TextInputHost.exe` / `TextInput.dll` 2608.26000.0.0, using Microsoft's public symbols and live call-stack tracing.

### Where the hide comes from

- The hide is not decided inside the Touch Keyboard itself. On a qualifying key press, the shell sends `TextInputHost.exe` a change request: `CCoreKeyboardClient::OnShellStateChanged` (`windows.ui.core.textinput.dll`) -> WindowsUdk `OnScreenInputManager` -> `ShellViewPositionAndSizeManager::OnChangeRequested` / `OnChangeRequestedInternal` (`TextInput.dll`), which then deactivates and hides the view.
- The request carries `RequestKind = 0` (hide) and `RequestSource = 3`. `ShellViewPositionAndSizeManager::GetIsHardwareKeyboardMode` treats source `3` as hardware-keyboard input.
- Physical key presses and VoiceBot key presses produce the identical request.
- Closing with the keyboard's own X button uses a different path (`PrimaryViewTryHide`, reason "Close button pressed"). A keyboard-input hide can therefore be told apart from a deliberate close by the user.
- A temporary experiment that ignored only `RequestSource = 3` hide requests kept the keyboard open during physical and VoiceBot input, while the X button still closed it. An opt-in setting looks feasible.

### Other findings

- Not every injected key triggers the hide. `SendInput` into a WinForms or WPF test box did not hide the keyboard; Notepad and a Chromium-based browser did.
- Reliable visibility check: the visible keyboard is drawn in an `ApplicationFrameWindow` owned by `explorer.exe`, hosting TextInputHost's `Windows.UI.Core.CoreWindow` titled "Windows Input Experience". The frame's DWM cloaked state is `0` while the keyboard is shown and non-zero while it is hidden. `IsWindowVisible` stays true either way, which explains the misleading Win32 visibility noted above.
- `ITipInvocation::Toggle` has no effect on this build, and `IFrameworkInputPane` is not available (`E_NOINTERFACE`), so the classic show/hide APIs cannot be used for a workaround.

### Requested fix

An accessibility setting such as "Keep the touch keyboard open when I use a physical keyboard or other input tools" that ignores `RequestSource = 3` hide requests, while explicit closes (X button, user dismissal) keep working.

## Current Conclusion

> The Touch Keyboard hides because the shell sends it a hide request tagged as hardware-keyboard input (`RequestSource = 3`) whenever a qualifying key is pressed, including keys sent by voice-control software. There is no Registry setting or supported API to opt out. The fix has to come from Microsoft, and the request source makes a targeted opt-in setting straightforward.

## Reported to Microsoft

- Microsoft Disability Answer Desk chat (November 2026): directed to Feedback Hub; no escalation path or case number was offered.
- Feedback Hub: submitted as an accessibility issue, link to be added.

## Research Status

Done:

- Traced the runtime hide request to its handler and request source (see Update above).
- Confirmed the classic show/hide APIs are not usable on current builds.
- Confirmed physical and VoiceBot input take the same hide path, separate from the X button.

Still open:

- Test a keep-open watchdog that reopens the Touch Keyboard right after it is hidden, as an interim workaround that does not touch Windows code.
- Test whether VoiceBot has alternate input modes that avoid triggering the hide behavior.
- Identify which component on the shell side (explorer / text input service) issues the `RequestSource = 3` request.

## Safety and Scope

Windows binaries on disk were not patched, replaced, or modified.

One temporary in-memory experiment was run on the author's own machine to confirm the fix idea. It was removed by restarting the Touch Keyboard, and no files were changed.

Registry writes during testing were temporary, scoped to `HKCU`, and restored or removed after each test.

This repository is intentionally minimal so it can be shared publicly without exposing private user data.

