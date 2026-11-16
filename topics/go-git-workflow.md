# Git & Team Workflow interview questions

go.mod and go.sum conflicts, module tags and pseudo-versions, retract, stacked branches with --update-refs, go generate drift, migration clashes. Junior · 18 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-git-workflow/)** · [All Go topics](../README.md#all-topics)

### 1. `go get example.com/lib@main` records `v0.0.0-20261024101530-3f9c2e1a7b4d`. What are a commit, a branch and `HEAD`, and why does Go pin the commit, not the branch?

A commit is a snapshot named by its hash, a **branch** is a movable pointer to the newest commit of a line of work, and `HEAD` marks what a checkout is on. Go resolves `@main` to the commit the branch points at right now and records that hash, because tomorrow the branch will point elsewhere.

[Full answer →](https://irbisa.com/topic/go-git-workflow/#q-76101)

### 2. A server builds your Go service from a git checkout. Why is `git fetch` followed by `git reset --hard origin/main` safer there than a plain `git pull`?

**`git fetch`** only downloads commits and moves `origin/main`, while `git pull` also merges them into the checked-out branch, so on a build box a plain pull can create a merge commit or stop on a conflict with a stray local edit and leave the service half-updated.

[Full answer →](https://irbisa.com/topic/go-git-workflow/#q-76102)

### 3. What is the difference between merging `main` into your branch and rebasing onto it, and why does the rebase keep stopping on `go.sum`?

A merge combines both histories in one new commit, while a **rebase** re-applies your commits on top of `main` one at a time, so every commit of yours that touched `go.sum` can collide with `main`'s changes and stop the rebase again.

[Full answer →](https://irbisa.com/topic/go-git-workflow/#q-76103)

### 4. How do you resolve a conflict in a `.go` file, and which conflicts does Git not report at all, such as two branches adding migration `000042`?

Edit the file so it keeps both changes, delete the markers, then run `gofmt`, `go build ./...` and `go test ./...`; Git only flags overlapping lines, so a **semantic conflict** such as two migrations numbered `000042` merges silently and fails at deploy time.

[Full answer →](https://irbisa.com/topic/go-git-workflow/#q-76104)

### 5. Mid-way through `feature/grpc`, a security fix on `main` (module path `/v2`) must also reach `release/v1` of your library. How do `git stash` and `git cherry-pick` do it?

Shelve your edits with `git stash -u`, switch to `release/v1` and **`git cherry-pick -x`** the fix: Git copies that one commit as a new commit, and `-x` notes where it came from. Import paths usually conflict, because `main` imports `example.com/lib/v2/...` and v1 does not.

[Full answer →](https://irbisa.com/topic/go-git-workflow/#q-76105)

### 6. What belongs in `.gitignore` for a Go service, and why must `go.sum`, and `vendor/` if you vendor, be committed?

Ignore build output and machine-local files such as compiled binaries, `coverage.out`, `.env` and **`go.work`**, and commit `go.mod`, `go.sum` and, if you vendor, `vendor/`, because every build reads them.

[Full answer →](https://irbisa.com/topic/go-git-workflow/#q-76106)

### 7. After a merge, `go.mod` has conflict markers in its `require` block. How do you resolve it, and why is "take one side, then `go mod tidy`" wrong?

Merge the `require` lines by hand, keeping every module either side needs and the **higher version** where both changed one, then run `go mod tidy` and build. Taking one side and letting tidy re-add the rest hands the other side's imports the newest releases, not the versions it tested.

[Full answer →](https://irbisa.com/topic/go-git-workflow/#q-76107)

### 8. Your last commit, not yet pushed, added `vendor/` with 4,000 files by accident next to a real code change. Which command fixes it best, and what do the others do?

```shell
# feature/orders, nothing pushed yet
#   d4 Add order cancel endpoint   <- HEAD
#      (internal/orders/cancel.go, plus vendor/ added by mistake)

git rm -r --cached vendor && git commit --amend --no-edit   # A
git reset --soft HEAD~1                                    # B
git reset --hard HEAD~1                                    # C
git revert HEAD                                            # D
```

**`git rm -r --cached vendor`** with `git commit --amend` (A) fits best: it drops `vendor/` from the commit, keeps the files on disk and rewrites a commit nobody else has. B also works with extra steps, C destroys your code change, and D leaves 4,000 files in history for good.

[Full answer →](https://irbisa.com/topic/go-git-workflow/#q-76108)

### 9. Your change is three stacked branches, `db`, `repo` and `handler`, each a PR on the previous one. After a review fix in `db`, how do you rebase the whole stack at once?

Check out the top branch and run `git rebase -i --autosquash --update-refs origin/main`: Git replays the whole stack and, thanks to **`--update-refs`**, moves the `db` and `repo` labels to the rewritten commits too; then force-push all three with a lease.

[Full answer →](https://irbisa.com/topic/go-git-workflow/#q-76109)

### 10. You ran `git stash drop` on half a day of work on a Kafka consumer. Can you get it back, and how does that differ from finding a lost commit in `git reflog`?

Usually yes: a stash is stored as a commit and dropping it only deletes the reference, so **`git fsck`** finds it as a dangling commit and `git stash apply <sha>` restores it. An ordinary lost commit is easier, because `git reflog` still lists it.

[Full answer →](https://irbisa.com/topic/go-git-workflow/#q-76110)

### 11. A table test in `internal/pricing` fails on `main`. How do you find the commit that broke it with `git bisect run` and `go test`?

Mark `HEAD` bad and a known-good tag good, then hand bisect the test command: **`go test` exits 0 on pass and 1 on failure**, exactly the signal `git bisect run` needs, so the simplest form needs no script at all.

[Full answer →](https://irbisa.com/topic/go-git-workflow/#q-76111)

### 12. How do Go projects usually write commit messages, and how does that style compare with Conventional Commits?

Many Go projects follow the Go project's own style: the subject starts with the **package path** it changes, then a lowercase phrase that completes "This change modifies Go to ...", as in `net/http: add Server.ShutdownTimeout`; the body explains why and ends with `Fixes #123`.

[Full answer →](https://irbisa.com/topic/go-git-workflow/#q-76112)

### 13. What do you look for when reviewing a pull request to a Go service, and how does the author make that review easy?

The author keeps the pull request small, explains why and how it was tested and marks generated files; the reviewer reads **error handling, context and concurrency** before naming and style, which `gofmt` and the linters already settle.

[Full answer →](https://irbisa.com/topic/go-git-workflow/#q-76113)

### 14. Trunk-based development, GitHub flow or GitFlow: which fits a Go service deployed several times a day, and which a Go library that still supports v1?

A service fits **trunk-based development**: short-lived branches merge into `main` within a day or two, CI builds an image from each merge, and unfinished work hides behind flags. A library adds a release branch such as `release/v1` only for each older major version it still patches.

[Full answer →](https://irbisa.com/topic/go-git-workflow/#q-76114)

### 15. Your repository commits sqlc, protobuf and mockgen output. How do you make sure nobody edits it by hand or forgets to regenerate it?

Produce all of it through `go generate ./...` and let CI **regenerate and diff**: if `git diff --exit-code` finds changes after generation, the committed code is stale or hand-edited and the check fails.

[Full answer →](https://irbisa.com/topic/go-git-workflow/#q-76115)

### 16. A `docker-compose.yml` with a production `DATABASE_URL` and an AWS access key was pushed. What do you do, and why is deleting the lines in a new commit not enough?

**Rotate first**: change the database password and deactivate the AWS access key in IAM, because the values stay in history, in every clone and in CI caches, and a new commit only removes them from the latest version. Then rewrite history and force-push.

[Full answer →](https://irbisa.com/topic/go-git-workflow/#q-76116)

### 17. PR #31 added a pgx pool and was reverted on `main` after it exhausted connections. The fixed branch then merged cleanly, yet `database/sql` is still in use. Why?

```shell
git switch main
git merge --no-ff feature/pgx-pool       # PR #31: four commits
git revert -m 1 HEAD                     # too many connections: undo it
git push

git switch feature/pgx-pool
git commit -am "fix: set DB_MAX_CONNS=20 in deploy/values.yaml"
git switch main
git merge feature/pgx-pool               # deploy/values.yaml | 1 +
```

**The four pool commits are still in `main`'s history**, and the revert commit only undid their effect, so the second merge brings in just the one-line config fix and applies it to code that went back to `database/sql`.

[Full answer →](https://irbisa.com/topic/go-git-workflow/#q-76117)

### 18. How does a Git tag become a Go module version, and what breaks if you move or delete a tag that was already published?

A semver **tag** such as `v1.4.0` on a commit is the release: `go get example.com/lib@v1.4.0` resolves it, and the module proxy and checksum database record that version's content for good, so a moved tag serves users the old code or a checksum error.

[Full answer →](https://irbisa.com/topic/go-git-workflow/#q-76118)
