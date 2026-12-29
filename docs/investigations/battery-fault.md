[← Back to overview](../../README.md)

# The laptop that dropped keystrokes

## Symptoms

- It shut off instantly when unplugged.
- Windows reported that no battery was detected.
- The keyboard and trackpad kept freezing for about a second at a time.

I opened it up and checked the battery and its connector. The pins were straight and clean, and reseating the battery changed nothing.

![Inside of the Asus laptop with the keyboard removed. The battery runs along the top, next to the hinges.](../../images/inside.jpg)

*The laptop with the keyboard off. The battery is the long black bar along the top. Serial numbers are covered.*

## Finding the cause

The input freezes took longer to figure out:

| Theory | Test | Result |
|---|---|---|
| Windows was overloaded (CPU and disk were above 90%) | Installed Debian with no desktop and tried again | Keys still dropped, so this wasn't the main cause |
| Loose keyboard ribbon cable | Typed the alphabet and all ten digits at the login prompt | 17 of 36 characters were missing, including letters that had worked earlier. The trackpad has its own cable and froze too, so one loose cable didn't fit |
| The dead battery was interfering with keyboard input | Removed the battery and tried again | Fixed |

The typing test, where I pressed every letter and digit in order:

![Login prompt showing abdefilprsuwz124689, with 17 of 36 characters missing](../../images/typing-test.jpg)

The part that caused it:

![The battery after I took it out of the laptop](../../images/battery.jpg)

## What I think happened

My best explanation is that the chip that handles both the keyboard and the battery kept stalling while it tried to talk to a dead battery. I haven't proven that. I also had to reconnect the ribbon cables when I took the battery out, so I can't completely rule them out.
