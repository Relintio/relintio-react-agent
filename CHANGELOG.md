# Changelog

All notable changes to `@relintio/react-agent` will be documented in this file.

Releases before 2.1.1 predate this file. What changed in them is described in the
README and in the platform changelog at <https://relintio.com/docs/changelog>.

## [2.1.1] - 2026-08-14

### Changed
- **The README now states which protection layers this package enforces, which is none of them, and why that is deliberate.** Geo fencing, the VPN and proxy shield and SEO Safety are decided on the server, from facts a browser cannot see and could not be believed about; Obsidian's browser-side guards are delivered as markup by the server agent that rendered the page rather than by this package. The previous text left all of that to be inferred from silence, and the inference a reader draws from silence about a security product is that installing it covers them.

  No code changed, so only the patch version moves. It moves at all because a README ships inside the npm tarball: a developer installing this package reads the copy that came with it, so a correction that is never released is a correction nobody receives.
