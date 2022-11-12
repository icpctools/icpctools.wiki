CDS
- Should do shared streaming downloads, similar to how we do reaction videos.
- Events where there is no change when connecting to DOMjudge.
- Idea: test webcams and desktop in background and dynamically add to feed with correct mime type.
- Would be nice for countdown pause time to show up on all CDSs.
- CDS button to download latest builds of each tool and put in /present.
- Video streams not cut off at freeze.
- Downloads aren't deleting temp files after conflicts (with another CDS).

Balloon printer
- isCDS/updates aren't checked if you use the dialog.
- Blank teams after restart and accepting saved data.
- Error when checking for updates.

Presentations
- Check text helper resizing/fit to width.
- Apache Batik won't load the {sw} emoji.
- Not resetting after the contest hash changes.
- Graphics animation format.
- Team intro world map - ability to type in a team id.
- Team intro - skip empty groups.
- Person pres not updating after initial person?
- Increase clock top speed (for flipping at freeze).
- Shared /present folder?
- Tile pres summary: should be green, yellow, red (new).

Presentation Admin
- Thumbnails not working... sometimes.

Resolver
- Event feed with file references that weren't on disk; these weren't cleaned up.

**Fixed**

CDS
- "Disconnecting client with existing uid" listed lots of time in logs.
- If cdsConfig.xml is corrupt, there's no web UI.
- Award compare - arrays like team_ids doesn't work.

Coach view
- Only 1 instance shown in CDS at a time.
- Caused CPU spike by hour 4 - related to websocket?

Award Util
- Remove group award names.