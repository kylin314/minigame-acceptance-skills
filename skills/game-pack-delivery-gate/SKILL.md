# Gate a Game Pack Before Delivery

## List what the pack must contain

- Use this gate whenever you hand the user or the programmer a game pack, such as a slice pack, an integration pack, a development pack, or a modification-notes pack for the WeChat mini-game.

- Write the required artifact list before you package anything. Take it from the governing document for the pack, such as the audit list, the modification notes, or the slice manifest.

- Count the files on disk against that list and name any file that is missing. A pack with a missing item does not ship.

## Run the gate checks

- Composite every page from the slices and compare each composite against its approved mockup before a slice pack ships. Ship the composites inside the pack so the receiver can repeat the comparison.

- Check the pack against the platform limits that apply to it. The WeChat main package stays at or under 4 MiB, all subpackages together stay at or under 30 MiB, and runtime images ship as PNG or JPG, never webp.

- Check that every dynamic slot the design leaves blank is documented with its coordinates in the manifest, and that no generated text sits where the programmer is meant to draw text in code.

- Give the gate a verdict on its own first line: READY, CONCERNS, or NOT READY. List the failed items under the verdict with the step that produces each one.

- Never create a filler file or a simplified substitute to turn a failed item into a pass. A missing artifact is a finding, and the gate names the skill or step that produces it.

- Run every gate count and read-back fresh in this packaging run, against the archive actually being delivered. Numbers carried over from a previous pack, a worker report, or the build log do not pass the gate; the verdict line cites this run's entry count, byte size, and read-back result.

## Hand the archive mechanics to the document skill

- Build and verify archives with [Verify Document Deliveries](~/workspace/custom-skills/verify_document_deliveries/SKILL.md). That skill owns the two-version zip build and the read-back check for packs with Chinese filenames.

- Own only the game-specific gate in this skill: contents, composites, platform limits, and slot documentation.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for saving a finished pack where the user can open it.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Deliver a single corrected file on its own when only one file in an already delivered pack changed. Say plainly that the earlier archives still hold the old version instead of rebuilding the whole pack.
