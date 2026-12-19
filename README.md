# reunion-video

A workflow for taking a short film from reference intake through an animatic and a first motion test. Keep the working materials in a private workspace. This public branch contains only the workflow and a blank shot list.

## Prepare the reference library

1. Preserve original filenames and bytes. Give each source a stable ID and record its checksum, permissions and any viewing limits in a private manifest.
2. Reserve independent examples for evaluation before choosing generation references.
3. Store derivatives separately. Record the source ID, time range and processing settings for each excerpt. Distinguish observed behavior from interpretation and fictional direction.

## Review the edit

Time the scene against a local sound mix. Once the dialogue and pauses work, hold that track fixed during visual comparisons. Review the same moment in pairs, changing one feature at a time where possible. Record the choice and any unresolved concern.

Assemble the selected stills against the mix. Compare a camera move with a cut to a detail by keeping the rest of the sequence unchanged. Check the return to the speaker's face against the words that need the reaction.

## Prepare a motion test

Copy the [blank shot list](shot-list.csv) into the private workspace. Use one row per cue and number the stills in playback order. Measure times from the start of the approved edit. Frame numbers start at zero and the out frame belongs to the next shot.

Convert each boundary with `round(seconds * fps)`. At 25 fps, 2.04 seconds starts at frame 51. At 24 fps it starts at frame 49. Converting absolute boundaries avoids accumulating rounding errors across shots.

- Export a silent picture guide and keep the approved audio master separate.
- Choose a short interaction that tests movement, eye contact and continuity. Record any extra hold frames needed for the generator's minimum duration.
- Check permissions, retention, training, deletion, account restrictions and cost before any transfer. Obtain approval for the specific material and any spend.
- Compare the result against the reserved examples and the original timeline. Trim extra holds, restore the master audio at its original speed and check dialogue sync.

## Before publishing

The ignore rules admit only the three bootstrap files. They cannot protect private edits inside tracked files. Review `git diff --cached --name-status` and `git diff --cached` before each commit. Check the complete branch history and diff against the public base before pushing.
