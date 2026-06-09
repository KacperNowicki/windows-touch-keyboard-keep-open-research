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

## Current Conclusion

The current best answer is:

> Candidate Registry values exist, but the tested candidates do not affect this behavior. No Registry gate has been observed yet. The hide appears to be runtime command/event behavior in the modern text input stack.

This is not the same as saying the problem is impossible to solve. It means the next useful work should focus less on guessing Registry values and more on tracing the actual runtime hide request.

## Next Research Directions

Useful next steps:

- Trace runtime hide events with administrator ETW sessions.
- Inspect COM, WinRT, ALPC, and WNF routes around `TryHide`, `tipinvocation_tryhide_called`, and hardware-keyboard detection.
- Find whether `TabTip.exe`, `TextInputHost.exe`, or the modern text input stack exposes a supported show or keep-visible API.
- Test a keep-open watchdog that reopens the Touch Keyboard immediately after VoiceBot input.
- Test input-origin alternatives that avoid the hardware-keyboard hide branch, such as text insertion routes that do not look like physical keyboard events.
- Test whether VoiceBot has alternate input modes that avoid triggering the hide behavior.
- Ask Microsoft, OpenAI, assistive-technology developers, and accessibility engineers to help identify or build a supported mechanism.

## Safety and Scope

Windows binaries were not patched, replaced, hooked, or modified.

Registry writes during testing were temporary, scoped to `HKCU`, and restored or removed after each test.

This repository is intentionally minimal so it can be shared publicly without exposing private user data.

