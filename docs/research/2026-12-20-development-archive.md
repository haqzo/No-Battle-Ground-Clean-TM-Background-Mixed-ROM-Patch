# Mixed ROM Patch development archive — 2026-12-20

Preserve the current combined visual patch, existing community author attribution and installation instructions. Scope: Pokémon Black visual changes. Do not silently expand compatibility to other ROM versions.

## Future qualification

- Document patch source and attribution, clean input revision and checksums, exact output patch format, output checksums and compatible region.
- Test each component separately and together on a legally supplied clean input.
- Check normal battle, encounters, TM background and failure handling on incompatible input.
- Verify reproducible patch application and avoid overwriting the player's input.
- Store only authorized patch files and documentation; never upload ROM or game dumps.

No new patch, ROM writes, runtime tests or release were performed in this archive pass.

## Branch workflow

- `main`: approved, published code, documentation and releases.
- `develop`: ongoing development, research, testing, and candidate preparation. Publicly visible; not a private branch.
- Use additional branches only for isolated work that requires them. Preserve existing historical branches.
- Never treat a development commit as a release. Record the exact candidate and verification evidence; obtain owner approval before merging or publishing.
- Preserve stable README, release versions and downloads on main. Use project-specific instructions when stricter.
- Keep raw client dumps, ROMs, personal recordings, credentials and unpublished binary candidates out of public commits. The owner retains private build archives. Record filenames, checksums and test status here.

## Test record format

| Field | Record |
|---|---|
| Candidate | Exact version / commit |
| Platform | OS, client revision, UI scale |
| Package | Filename, SHA-256 |
| Changes | Scope and relevant files |
| Static validation | Checks performed, result, limitations |
| Runtime validation | Steps, screenshots or approved evidence, pass/fail |
| Regression | Expected vs actual and affected scope |
| Publication | Pending owner approval / approved exact candidate |

Do not label unrun tests as passed.