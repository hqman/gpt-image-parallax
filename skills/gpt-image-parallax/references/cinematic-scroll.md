# Cinematic scroll controlled by native scrolling

## Read the motion reference

Review frames before, during, and after the major scene changes. Record what stays fixed in the viewport, the order of each scene, which planes slide or scale, the direction and material of each foreground transition, and how the copy leaves and returns. If an original example exists in the project, inspect its timing and layer geometry. Treat the observed motion as a deliverable even when the visual direction or photos change.

## Build a single stage

Put the opening, story scenes, and finale in one viewport-sized sticky stage. Give its parent enough native document scroll for all chapters. Map `scrollY` to chapter rest windows and intervening transition windows, with explicit start and end values. Use the same progress value for image transforms, clip masks, foreground props, and copy. Make the stage occupy the viewport throughout the final rest window. Use ordinary reflowing sections with reduced motion or JavaScript disabled.

Use distinct speeds for the photo plate, an isolated subject where appropriate, and near foreground. Keep visual surfaces oversized in the direction of travel so they cannot expose a blank edge. Frame wide and portrait independently. Confirm there is a stable view of the subject and readable copy between transitions.

## Cover the boundary

If the reference uses a physical foreground wipe, align the incoming scene's clip edge to a fully opaque region of the moving prop. For a sideways column, move the prop's center across the viewport and reveal the next scene from behind that center. For a rising beam, use the same calculation on the vertical axis. For two closing doors, bring both panels together with a slight overlap, switch the backdrop only while they are closed, and reopen them. Choose the transition the reference calls for. A dissolve alone cannot reproduce a foreground wipe.

Keep transition state a pure function of scroll progress so reverse scroll reconstructs the same frame. Do not tie the incoming scene to a timeout or to the direction of the last wheel event. Disable pointer interaction and keyboard focus on inactive chapter controls. Keep deep links and navigation useful in both the pinned and static layouts.

## Test actual scroll

With scroll hooks disabled, use wheel or touch input to cross each transition and reverse. Verify the stage stays pinned and its dimensions are stable, the visible scene advances, at least two depth planes differ in motion, and each foreground wipe covers the moving clip seam. For doors, inspect the frame when the backdrop swaps. Repeat around transition boundaries to check for flashes and at rest stops to check readability. Add short-laptop and phone viewport checks, then run the static reduced-motion path independently. Use the QA capture runner to save representative resting and intermediate frames after the functional checks pass.
