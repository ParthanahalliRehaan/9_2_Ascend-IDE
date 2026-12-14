# Architecture

## Git checkpointing (Person 2)

### Decision: shell `git` instead of the `git2` crate

| | `git2` crate (libgit2) | Shell `git` (`std::process::Command`) |
|---|---|---|
| User needs git installed | No, it is bundled | Yes |
| Build setup | C library, may need cmake/OpenSSL, slower builds | None, plain Rust |
| API | Large, low-level, easy to misuse | Same commands the team already uses |
| Debugging | Read libgit2 errors | Run the same command in a terminal |
| Corrupt-repo recovery | Harder to script | `git fsck`, `git reset`, re-init are one-liners |
| Speed (500-commit repo, Week 12 budget < 500 ms) | Faster | Slightly slower, process start cost, but within budget for our operations |

**Chosen: shell `git`.** Reasons: the team is learning the git workflow, so being able to reproduce any app operation by hand in a terminal matters more than the speed gain. It avoids native build problems on three OSes. Every student on this project already needs git installed. If benchmarks in Week 12 miss the 500 ms budget, `git2` can replace the internals of `git.rs` without changing the Tauri command signatures.

Rules for the implementation in `apps/desktop/src-tauri/src/git.rs`:
- Always run `git -C <project_path> ...`. Never rely on the app's working directory.
- Pass `-c user.name=... -c user.email=...` on commits so they never fail on a machine with no git identity.
- Check the exit code and capture stderr. Return it to the app as a typed error.
- The student's project repo is separate from this repo. The app never touches this repo's history.

### What a "day checkpoint" is

A checkpoint is one commit in the student's project repo, plus a tag `day-N`.

**When it is created**
- `day-0`: when the project is created (`init_project_repo`). It contains the initial folder structure and `IDEA.md`, plus the instructions file.
- `day-N`: when the student finishes day N and the day review has run. It is created at the end of the day, never in the middle.

**What it contains**
- A full snapshot of the project working tree: all tracked and untracked files, respecting the project's `.gitignore`.
- Secrets and build output (`.env`, `node_modules/`, `target/`, `.venv/`) are excluded through the project's `.gitignore`.
- Commit message: `checkpoint: day-N`.

**How the diff for review is made**
`get_diff_since_last_checkpoint` stages everything (`git add -A`) and runs `git diff --cached <last day tag>`, so new files are included. The result is sent to the review agent as `diff`.

**How reset works**
`reset_to_checkpoint(day)` runs `git reset --hard day-N` followed by `git clean -fd`. It is used when a paste violation is detected. All work since that checkpoint is discarded.

### Open questions (decided in Week 3)
- What to do with uncommitted changes at reset time: stash first or abort the reset.
- Recovery from a corrupted repo: re-init from the last good `day-N` tag.
- First day with no prior checkpoint.