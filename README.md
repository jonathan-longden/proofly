# PROOFLY 0.4 — Professional Reports

Upload these five files to the root of the existing GitHub repository, replacing the previous versions. Commit to `main`; GitHub Pages will redeploy.

## New in 0.4
- Standalone downloadable HTML inspection report (no popup window).
- Evidence photographs embedded in the report where they are images.
- Professional layout with session metadata, findings, review status, evidence hashes and scope limitations.
- A Print / Save as PDF control inside the downloaded report.
- Report generation recorded in the session event history.
- AI Vision status panel that clearly shows automated recognition is not yet connected.
- Service-worker cache version bumped to refresh the deployed application.

## AI Vision status
This release does not run a computer-vision model. No automated detections or confidence scores are fabricated. The next milestone is to connect a validated model through a secure inference route, starting with road-surface defects.

## Preserve existing evidence
The IndexedDB database name and schema are unchanged. Do not clear browser/site storage. Existing local sessions should remain on the same device and browser. Export important proof packages as backups.

## Report workflow
Open a session → Generate inspection report → the HTML report downloads. Open it from Downloads → use the Print / Save as PDF button.

## Limitations
Device time/location are not independently authenticated. Hashes demonstrate file consistency against recorded fingerprints, not scene authenticity. This is not a certified evidence service.
