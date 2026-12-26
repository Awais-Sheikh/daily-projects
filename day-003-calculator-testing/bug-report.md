# Bug Report

## BUG-001: Old history stays after starting a new number with a decimal point
- **Test case:** TC16
- **Browser:** Chromium 159 (headless), desktop size
- **Severity:** Low
- **Steps to reproduce:**
  1. Press `2 + 2 =`
  2. Press `.`
- **Expected result:** Display shows `0.` and the history line is empty, as it is when a digit is pressed.
- **Actual result:** Display shows `0.` but the history line still shows `2 + 2 =`.
- **Status:** Open
