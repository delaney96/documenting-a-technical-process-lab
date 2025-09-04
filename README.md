# Troubleshooting an issue
## PC unresponsive to wakeup requests via mouse/keyboard
When PC is asleep, user would prefer the convenience of waking via keyboard instead of having to reach for power button.

## Fixing the issue
- Windows is up to date, all known relevant drivers are updated, and saved all open documents in case access to BIOS is needed.
- Control panel > Hardware and Sound > Power Options > Change advanced power settings
- "USB selective suspend setting" changed to Disabled 
- Checked Device Manager > Keyboards > \[User's Keyboard\] > Properties > Power Management tab , ensured "Allow this device to wake this computer" is enabled
- Same property checked for mouse
- Settings in BIOS could be another factor, but settings largely vary between computers and aren't a factor in this specific instance, as the computer now wakes with mouse/keyboard.

# Issue Resolved


