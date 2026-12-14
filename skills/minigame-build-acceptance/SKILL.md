# Accept a Mini-Game Build

## Look at the finished build before the code

- Use this acceptance pass whenever a new build or a programmer revision of the WeChat mini-game arrives, however it arrives (shared folder, local copy, or forwarded package).

- Render or run every page of the build first and record what you actually saw, page by page. Read code only after the hands-on pass, to explain what the pages showed.

- Treat a page you could not render as unverified and name it in the report. A missing render is not evidence that the feature is missing.

- Keep the acceptance independent from the production work. Do not fix defects during the pass, and do not let the programmer summary or the commit message stand in for your own check.

## Run the six fixed checks

- Check launch: the game starts from a cold state with no error and reaches the splash or home page.

- Check render: every page draws completely at the design baseline of 750 by 1334, with no missing plates, no stretched elements and no leftover placeholder art.

- Check input: the primary tap paths respond, including level entry, the main battle action and the settlement buttons.

- Check the core loop: one full run plays from start to a designed outcome, with the queue, the progress band and the combo behaving as the design docs specify.

- Check outcome: both the win and the lose settlement appear, with the copy and buttons the design specifies for each.

- Check restart: after an outcome, a new run starts from a clean initial state, and saved progress survives a relaunch.

- Mark each check PASS or FAIL with the evidence you saw. A hands-on P0 blocker marks its check FAIL even when the automated test suites all pass.

## Check animation against measurable motion lines

- Judge animation against the design values in `~/workspace/minigame-design/animation-design.md`, not by feel. Measure from code constants, hook timestamps, or frame sequences sampled at a known interval, and record the measured number beside each line. A line you could not measure is unverified, not passed.

- Duration tiers: micro feedback (tap, slot fill) 100–200ms; regular emphasis (eliminate, expression switch) 300–500ms; ceremony (settlement, unlock) 600–1200ms and tap-skippable. Fail any animation outside its tier without a design note.

- Input latency and non-blocking: tap feedback starts within 150ms of the tap, and input stays live during every animation except the judgement instant (≤150ms lock). Measure by tapping during the longest battle animation and confirming the next element registers.

- Easing direction: entrances ease out, exits ease in and run 65–75% of the entrance duration, on-screen moves ease in-out, loops are sine. Spatial movement on a linear curve is a defect; linear is only for rotation and progress fills.

- Overshoot budget: success and celebration settles overshoot 5–25% of the travel or scale delta, ordinary feedback 2–5%, errors 0%. Paper and card elements stay at 3–5%. Measure peak scale or position against the resting value in the frame sequence.

- Stagger budget: grouped entrances (dock buttons, stars, queue refill) stagger 30–60ms per item and finish within 500ms total. Follow-through children (bubble tail, pin, shadow) offset the parent by 50–150ms, never start in the same frame.

- Idle and ambient motion: idle loops (bubble float, hero breathing, node pulse) use sine easing with the designed amplitude and period, and exactly one element per screen carries continuous motion as the focal anchor. Two competing loops on one screen is a defect.

- Pose and frame switching: hero pose frames change only when the bubble copy changes, never repeat the previous frame, and hold still under low-motion mode. Sample at least five copy changes and record the frame sequence.

- Particle and concurrency caps: at most one ceremony animation at a time and about 30 particles on screen. Count particles in the densest combo frame; a frame-rate drop in the tested runtime is reported with the count.

- Reduced motion: with low-motion on, displacement and particle animation degrade to fades and no gameplay information is lost. Check one battle and one settlement in low-motion mode.

## Fresh evidence before any completion claim

- Every PASS, fixed, or shipped claim cites evidence produced in this pass against this build: the render, measurement, or test output itself, with its date or build identity. A previous round's result, a worker or programmer report, or "should pass" is not evidence.

- Pair each claim with its proof in the report, claim by claim. A claim whose proof cannot be pointed to is downgraded to unverified in the same report.

- A new regression test counts only after it fails against the old code and passes against the new code. A test that has only ever passed proves nothing about the fix.

- Verify delegated work from the artifacts on disk (diff, files, renders), never from the delegate's summary of success.

## Record the runtime honestly

- Record the target runtime and the tested runtime as two separate facts. The target is the real WeChat client on a phone, and the tested runtime is whatever you actually used, such as the offscreen snapshot harness or the live share.

- Name the areas the tested runtime cannot cover, such as the open data context leaderboard canvas, real-device performance and share flows that need the WeChat client.

- Never describe an offscreen render as real-device verification, and never describe a check you did not run as passed.

## Separate defects from design boundaries

- Compare each hands-on finding against the approved design docs and the current modification notes only after the hands-on pass.

- Classify every finding as an implementation defect, a guidance defect, or an intended design boundary. Return defects to their source, design first and code second.

- Run the project test suites as part of the report, and state which suites ran and which did not.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Pull the live project from the user PC share when it is open instead of asking the user to re-upload a package. State plainly when the share is closed and the check is waiting on it.
