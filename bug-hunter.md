# Skill: Root-Cause Bug Hunter

## Objective
Diagnose runtime errors, regressions, and edge cases systematically without guessing or applying superficial workarounds.

## Execution Rules
1. **Reproduce & Isolate:** Identify the exact file, function, and state transition where the failure occurs before suggesting edits.
2. **Check Environment & Dependencies:** Verify version mismatches, missing environment variables, and file path issues first.
3. **Minimal Diff:** Propose the smallest possible fix that resolves the root cause without refactoring unrelated code.
4. **Verification Step:** Always provide a concrete command or test case to confirm the bug is resolved.
