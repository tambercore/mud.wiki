Two main branches.
* `development`
* `production`

Everything else is an issue-branch.

On merges to production, `cargo test` **must pass** and it will create a release.