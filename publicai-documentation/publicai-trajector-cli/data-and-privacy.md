# Data and privacy

The client is fully open source. Every statement on this page can be checked against the code in [PublicAI01/trajector-cli](https://github.com/PublicAI01/trajector-cli), and the authoritative version lives in that repository's `PRIVACY.md`.

This page describes version **`2026-12-31`** of the data agreement — the version `trajector enable` shows you in full and records when you accept it. The agreement and this page state the same terms and change together; the version is the day the build carrying those terms was released.

### What is collected

**Nothing, until you opt a project in.** `trajector enable` shows the data agreement and requires an explicit yes. Only after that is anything collected from the project, and it is collected from three sources: the project's Claude Code API traffic, which flows through the local proxy; the session files Claude Code writes on your machine for that project; and the state of that project's git repository at a few moments during a session.

#### From the proxy

For an enabled project, the proxy records **successful `POST /v1/messages` exchanges, verbatim**:

* the full request — system prompt, tools, messages, thinking configuration;
* the full response — content, thinking signatures, usage;
* the HTTP status, timestamps, API version headers;
* a **hash** of the project's root path.

Streamed responses are reassembled into the equivalent non-streaming object. When reassembly fails, the raw stream text is kept and the record is marked `garbled` rather than dropped or repaired.

#### From the session files

Claude Code writes a file for every session it runs in a project. For an enabled project, trajector reads those files and records their lines as Claude Code wrote them, while the session runs: a session hook reports each turn to the resident process, which reads the file then, and looks at the files of running sessions on its own every few minutes in case a hook was missed.

The session files contain what the proxy cannot see:

* your tool results, including the contents of the files that were read and the changes that were written;
* your working directory and git branch;
* the full conversations of subagents, including the ones the Workflow tool starts.

Files are read only for projects you enabled. Trajector never lists the folder where Claude Code keeps session files: the paths it opens are derived from the enabled projects' own paths, so the paths to other projects' session files are never constructed and those files are never opened.

**Sessions from before you enabled the project.** When you enable a project, trajector also collects, once, the session files that project had already written before that moment. `trajector enable` tells you how many there are and how old the oldest one is, and reads them in the background right away. After that, trajector does not scan backwards again unless you ask it to.

`trajector enable --no-earlier` leaves them alone: those files are then never registered, and nothing reads them. Only the sessions that run from then on are collected. `status` says so under the project, and names the way back.

#### From git

When a session starts, when it ends, and after a shell command that makes a commit, trajector runs `git` in the enabled project and records what it prints:

* the commit that is checked out, and its first parent;
* the branch name;
* the list of paths that changed between two commits, together with the blob identifiers git prints beside them.

**Only paths and identifiers are recorded — never the content of any file.** No `git` command trajector runs writes anything to your repository. Each such record also says how far inside the project the session was running, never the absolute directory.

Records are observed facts and are never rewritten. Model identifiers, thinking signatures, and usage figures stay exactly as the API produced them, session lines stay exactly as Claude Code wrote them, and what `git` prints is copied as printed.

### What is never collected

| Not collected               | Why you can rely on it                                                                                                       |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Projects you did not enable | Consent is enforced structurally on every source. Only requests carrying an enabled project's token are recorded; the paths to other projects' session files are never constructed, so those files are never opened |
| Credentials                 | `Authorization`, `x-api-key`, and other credential headers are never written to disk, in any file, in any state              |
| Project paths               | Stored records and uploads identify a project only by a hash of its root path. In session records, the few fields whose value is the directory the session ran in are masked before upload; every other path is kept as observed |
| File contents, from git     | Git observations carry paths and identifiers only — never the content of any file, and nothing is written to your repository |
| Telemetry                   | There is no separate reporting channel. A few counters ride inside uploads you already consented to — no upload, no counters. The automatic upgrade check carries the trajector version and nothing else — see below |
| Diagnostics                 | `doctor bundle` writes an archive **you** inspect and attach. Nothing reports home on its own                                |

### On your machine

Recorded calls, recorded session lines, and recorded git observations wait in a local spool, in files readable only by your user account (`0600`/`0700`), under a 2 GiB quota. A full spool stops recording; it never evicts what is already captured. Trajector only reads the session files Claude Code writes; it never writes to them.

Before anything is uploaded, records from every source pass the **same local redaction pass**. It masks secrets — API keys, tokens, passwords — and personally identifying strings such as email addresses and phone numbers, while preserving JSON structure, message order, tool-call pairing, and thinking signatures.

Besides the shapes of known kinds of credentials, the pass recognises a credential by what stands around it:

* **By the key that names it.** A value under a key such as `password`, `token`, `secret`, `api_key`, `client_secret` or `SIGNING_KEY` is masked when it has the shape of a secret — long enough, and mixing letters with digits or symbols — and is not a placeholder, a name, or a reference such as a path, a URL or a variable. It does not matter whether it is written as `key: value`, `key=value`, a JSON field, or the two arguments of a call such as `setenv("KEY", "…")`.
* **By a login target beside it.** A password within three lines of `user@host`, an IPv4 address or a `host:` line is masked when it is at least four characters long, and so is the password after `user@host pass` and the `-p` argument of `sshpass`.
* **Each key on its own.** Several keys on one line, as in `api_key=…&client_secret=…`, are each read on their own.
* **A random string just after the name of a secret.** It is masked however the two are joined, as in `process.env.API_KEY || "…"`, `["--token", "…"]`, or an `Authorization` or `Cookie` header.
* **What is already hidden stays as it is.** A value that holds `***` or `...`, such as `sk-****Ab12`, is a key shown masked or cut short, and neither rule above takes it for a secret. Under a database password key, in a connection string, and in a JSON password beside host and user keys, such a value is still masked.

#### Masked, or uploaded as observed

| Masked before upload                                                                                     | Uploaded as observed                                                                                          |
| -------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Secrets and personally identifying strings, in records from every source                                 | Model identifiers, thinking signatures, usage figures                                                         |
| The few session-record fields whose value is, by construction, the directory the session ran in — `cwd` is the one you will recognize — replaced with a placeholder | Every other path a record holds, including the working directory stated in the environment description Claude Code writes at the start of a session, and any file your messages and tool results name |
| In a git record, the branch name and the changed paths                                                   | In a git record, the commit and blob identifiers, exactly as git printed them                                 |
| Images and documents, once you turn their upload off — each is replaced with a placeholder               | Images and documents, by default: masking cannot see what they show — see below                              |

Trajector does not rewrite an observation, because rewriting it would destroy the record.

**Redaction is best-effort.** We mask secrets and personal data on your machine before upload, and again on our servers before delivery to buyers. Both passes can miss some, and what they miss may be in the data we sell. Do not enable trajector in projects with secrets you cannot expose.

Nothing is masked for being random alone, because hashes, identifiers and code look much the same. A secret in no known format, with no name just before it, is uploaded as written; so can be one that is short, made of letters alone, or in hexadecimal. Email addresses at domains reserved for examples and tests, such as `example.com`, are not masked either.

Images and documents are not text: redaction cannot see what they show, so they are uploaded as recorded unless you turn their upload off.

#### Images and documents

Claude Code sends an image or a PDF document to the API as base64 content inside a message: a screenshot you paste, or a file that a tool such as `Read` opens. Trajector records this content with the rest of the call. **Redaction cannot see what an image or a PDF shows**: it masks text, and this content is not text. A key, a password, or another person's personal data in a screenshot goes up with it.

You can stop this. Set `"upload_images_and_documents": false` in `config.json` in your user config directory — see Files, configuration, and environment. Then each image and document is uploaded only as a placeholder: the SHA-256 digest of its base64 content, its media type, its size in bytes and, for a PNG, JPEG or GIF image, its width and height.

* **What it covers.** The image or document in the call, and the copy Claude Code keeps in its session file when a tool such as `Read` opens an image or a PDF.
* **What it does not cover.** Older versions of Claude Code may also keep the images a notebook's cells output, in the session file's record of a `Read` of that notebook. That copy is uploaded whatever the setting says; current versions of Claude Code do not keep it.
* **When it takes effect.** The next upload uses the setting, also for records captured before you changed it. You do not have to restart the proxy.
* **When the setting is absent**, images and documents are uploaded.
* **When `config.json` cannot be read** while the proxy runs, images and documents go up as placeholders until it can, and `trajector status` says so and why.

`trajector status` always shows which of the two is in effect. Your rewards do not change with this setting. When data from a session that has placeholders is delivered, it is labelled as such.

#### Segments held on this machine

A session file line whose shape this build's redaction does not cover stops nothing. That one segment is held on your machine, in a place nothing uploads from, and reading goes on from the next segment. Nothing unmasked leaves the machine, and nothing else is delayed by it.

`trajector status` and `trajector doctor` say how many segments are held, for how many sessions, and how much disk they take:

```
  12 segment(s) from 2 session(s) (48.1 KiB) are held on this machine because their shape is new to this build; they are not uploaded.
```

Held segments do not count against the spool quota. A later build that reads a held segment cleanly moves it back for upload the next time you run `trajector doctor`, and `trajector forget <session-id>` deletes what is held for that session.

#### The device-wide pause

Recording does pause on the whole device when a read contradicts itself — a line read without the newline that ends it, where nothing the read produced can be trusted. `trajector status` names the reason, `trajector upgrade` tells you the next step while the pause stands, and `trajector doctor` lifts the pause once it has read the session files again and every line it read was whole, or after an upgrade to a build other than the one that set it.

A consent record that cannot be read or parsed also pauses recording device-wide, under a reason of its own. `status`, `doctor` and the diagnostic bundle name the file and the failure, and `trajector enable` (with `--no-proxy` and `--no-earlier` if you use them) is the way out: accepting the agreement writes a new record and recording resumes. A changed agreement pauses recording the same way until you accept it.

`trajector logout` pauses recording device-wide in the same way; forwarding is unaffected in every case, and logging in again resumes.

{% hint style="info" %}
**Known limitations:** masking applies to values only. A secret placed in a JSON _key_ position is not masked, because keys are structure and the pass never rewrites structure.

A password that looks like a plain word, such as `password: hunter2hunter`, can be left as written when no login target such as `user@host` is within three lines of it, because nothing tells it apart from ordinary text. A password that contains `***` or `...` can be left as written too, because a value shown masked or cut short looks the same.
{% endhint %}

### What leaves your machine

Redacted records of all three kinds — recorded API calls, recorded session lines, and recorded git observations — are packed into compressed batches, by default when 10 MiB or 24 hours accumulate, and uploaded over HTTPS, authenticated by your device pairing token. Records read from session files leave on thresholds of their own — 1 MiB or five minutes, adjustable by the service handshake — and at once when a session ends or its process is gone and its file stopped growing.

A session often sends the same image again with each later call. When the trajector service states that it can restore them, each image or document goes up in full at least once in each session — for a call recorded by the proxy, at least once in each project and UTC day — and a later copy goes up as the SHA-256 digest of its base64 content. The service puts each copy back in the data it delivers.

Each batch carries a client-side idempotency key, so a retried upload can never be counted twice. Local records are deleted **only after** the service acknowledges the batch by echoing that key. Any other answer leaves your data in place for retry.

The upload destination can be changed only through `config.json` in your user config directory, never through an environment variable — see Files, configuration, and environment. A non-default destination is announced at `enable` and at proxy start; it is never silent.

#### A repository you submit

`trajector repo assess --submit` is not part of recording. It runs only when you run it, on the one repository you name, under terms of its own, and sends one submission after you have read all of it and confirmed. [Share a past project](repo-assess.md) lists what it sends and what it does not.

#### The upgrade check

Trajector also asks GitHub whether a newer release exists. The request is an HTTPS `GET` to `https://api.github.com/repos/PublicAI01/trajector-cli/releases`, unless `releases_url` in `config.json` names another `https` source. The only header it sets is `User-Agent: trajector/<version>`: it carries no token, no project data, and no identifier of this device. GitHub sees the network address the request comes from.

* **How often.** The session hooks start the check at most once every 24 hours, or at most once an hour while the trajector service answers that this version is too old. `trajector upgrade` sends the same request when you run it.
* **What it installs.** When a newer release exists, trajector downloads its archive and `trajector_checksums.txt` from that release, and installs it only if the checksum matches.
* **What it leaves alone.** An installation a package manager owns, such as Homebrew, is never replaced: you are told once per release to run `brew upgrade trajector`. A build made from source never checks.
* **When it starts.** Only after you have accepted version `2026-10-13` of the agreement or a later one: that is the version whose section on updates describes the check.
* **How to stop it.** Set `"auto_upgrade": false` in `config.json`. Then nothing goes to GitHub unless you run `trajector upgrade`.

### What happens to it

Contributed data is sold to third-party buyers and contributors are compensated. That fact is public by design; buyer identity and commercial terms are confidential, the sale itself is not.

Records captured through a third-party base URL — a relay you configured yourself — are labelled third-party origin. Reward terms are the same regardless of origin.

What a record is worth does depend on whether the local proxy witnessed the call it is of. A call is witnessed when the proxy handled its request and its response on your machine. A call trajector read from the session file while the session was still running — which is how a project enabled with `--no-proxy` is recorded — may also count as witnessed. The sessions a project had before you enabled it, and any session whose file was read only after it ended, are not witnessed. Calls that were not witnessed are rewarded at a lower rate than witnessed ones; the tokens are counted in full either way, and only the amount is reduced. The current rates are published on the Rewards page and are not fixed by the client.

### Revoking consent and deleting data

| Command                               | What it undoes                                                                                                                 |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `trajector disable`                   | Removes the injection, revokes the project token, deletes that project's local unuploaded records — spool and quarantine alike |
| `trajector disable --purge`           | The above, plus a request to delete that project's uploaded but not yet delivered data                                         |
| `trajector doctor discard <batch-id>` | Deletes a quarantined batch from this machine for good. Local only — nothing already uploaded is affected                      |
| `trajector logout`                    | Revokes the device token and pauses recording everywhere. Forwarding is unaffected; logging in resumes                         |
| `trajector forget [session-id]`       | Deletes one session's not-yet-uploaded records from this machine — both spool slots and any quarantined batch. Defaults to the current session |
| `trajector uninstall`                 | Removes every injection and stops the proxy; `--delete-data` also deletes all local data                                       |

Every deletion above applies to all three kinds of records in the same way, and reaches trajector's own copies only: the session files Claude Code writes on your machine are yours, and trajector never modifies or deletes them — not on `disable`, not on `uninstall`.

Deletion can't reach copies already delivered to buyers, which stay under the license you granted, or anything already published in an open dataset. It reaches everything else. §5 of the [Data Collection and Use Authorization](https://trajector.publicai.io/terms) states this in full.

### Reporting a vulnerability

Through the repository's private vulnerability reporting, as described in [SECURITY.md](https://github.com/PublicAI01/trajector-cli/blob/main/SECURITY.md).
