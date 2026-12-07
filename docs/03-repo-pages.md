# Step 3: Reading a repository for the web

## What we built

| URL | Shows | Git behind it |
|---|---|---|
| `/GuyG/crypt` | Top-level files and folders | `git ls-tree HEAD` |
| `/GuyG/crypt/tree/main/lib` | One folder | `git ls-tree main:lib` |
| `/GuyG/crypt/tree/HEAD~1/` | The repo as it was one commit ago | `git ls-tree HEAD~1` |

The app never opens a file in `repos/` itself. Every page asks git through
`Open3`, using `--git-dir` to point at the bare repo, and turns the text git
prints into HTML. Nothing is "checked out" on the server. There's no working
copy at all, only git's database.

## Git's database: three kinds of object

Everything in `objects/` is one of three things, stored under the SHA-1 of its
own content:

- **blob**: the bytes of one file. No name, no permissions, just content.
- **tree**: one folder listing. Each line has a mode, a type, a SHA and a name.
  Entries point at blobs (files) and at other trees (subfolders).
- **commit**: one snapshot. It points at a tree for the whole project, at its
  parent commit or commits, and carries the author and message.

Here's a real commit from `crypt`, read with `git cat-file -p HEAD`:

```
tree c01a371bb810a0550e1eb6437ba33de1a0e4194c
parent 1aacab884222918281ea3286f0d7883f34d6c1d9
author GuyG <guy@example.com> 1796589000 +0200
committer GuyG <guy@example.com> 1796589000 +0200

Add lib/utils.py
```

Its tree, from `git ls-tree HEAD`, is exactly what the repo page shows:

```
100644 blob 26e3fa976cdbb8b011f4d2556da14be4874eefe5	README.md
040000 tree b135ce21054bc5b1b40986d2b0768b5bf0f2facd	lib
```

And `lib` is just another tree, from `git ls-tree HEAD:lib`:

```
100644 blob 576ec241fd16736ee1b8e96b62e4dfb5892ddccf	utils.py
```

That's the whole format our `ls_tree` helper parses: split on the tab to get
the name, then split the rest on spaces to get mode, type and SHA.

## How `HEAD~1:lib` is resolved

1. `HEAD` is a file containing `ref: refs/heads/main`.
2. `refs/heads/main` is a file containing one commit SHA. This is the only job
   `refs/` does: it gives human names to commits.
3. `~1` follows the commit's `parent` line once.
4. `:lib` looks up the entry called `lib` in that commit's tree.

So "going back in time" is just walking `parent` links through `objects/`.
Nothing is ever modified or deleted. A new commit adds new objects and moves one
ref forward, and unchanged files keep the same SHA, so they're shared between
snapshots instead of copied.

The same idea explains why the `:ref` part of our URLs accepts anything git
understands: branch names, `HEAD`, `HEAD~3`, or a raw SHA. We pass it straight
to git, and git resolves it.

## How it was done back then

Early GitHub's Rails app read repositories through **Grit**, a Ruby library
Tom Preston-Werner wrote in 2007. Grit had two ways in:

- **Shell out to git** and parse the output, just like `Open3` here. Simple and
  always correct, but every page view started several `git` processes.
- **Read objects directly in Ruby.** Loose objects in `objects/` are just
  zlib-compressed files, so Ruby could inflate them itself. Packfiles needed more
  work, but Grit learned to read those too. This avoided process start-up costs
  on hot pages.

As traffic grew, GitHub moved to **libgit2**, a C library implementation of git,
through the Ruby binding **Rugged** (around 2011 to 2013). Today the storage layer
is a separate service that replicates every repo across several servers. The
pages still ask the same questions, though: "what's the tree at this ref?" and
"what's in this blob?"

## Known limits

- Branch names containing `/` (like `feature/x`) don't work in `/tree/` URLs,
  because the route can't tell where the ref ends and the path begins. GitHub
  solves this by checking the longest prefix that matches a real ref.
- `/tree/main` needs a trailing slash (`/tree/main/`) to match the route.
