# 48Balls
48 32*32 objects @ 50Hz

## NOTES:
- This XEX currently does not work under SDX.  I will work on a fix.
- Code explanations to come
- Shared code resides at https://github.com/MoparStephen/Libraries

## AI disclosure
The demo is Stephen Anderson's (MoparStephen) code. Claude, Anthropic's AI assistant, wrote these changes:
- the fix that makes Setup_Cmap1 and Setup_Cmap2 wait for the blitter (July 2026);
- the removal of `__VBXE_AUTO__` (August 2026);
- raising the demo from 37 to 48 balls (`bcbs.asm`, `demo.asm`);
- the startup image generator (`tools/gen_layout.py`), and the removal of the measurement harness.

These commits carry a `Co-Authored-By: Claude` line.
