# Evolving local databases with senogir

Applications that ship SQLite databases eventually has to change their shape, on machines you cannot log into. This schema migration tool is built for that moment.

## Core ideas

1. **Scripts are the truth.** Ordered SQL files in your repository describe how any old file becomes a current one.
2. **The database remembers.** A bookkeeping table lists which steps have run and fingerprints their contents.
3. **All or nothing.** A step either lands completely or rolls back.

## Using it as a library

Most programs call senogir at startup, pointing it at the bundled script directory and the user's data file. If the file is already current, the call returns almost immediately. If it is behind, the missing steps run before your code opens its own connection. If it is newer than the program, you get a distinct error so you can ask the user to update instead of corrupting anything.

## Using it from a shell

The command line offers `status`, `apply`, `rollback`, and `check`. The last one replays every script into a blank file and compares it with a reference definition, which catches a forgotten file during review.

## Awkward changes

Renaming or retyping columns is where SQLite gets fiddly. Declare the target table and the rebuild is planned automatically, including the data copy. Where values need conversion, you supply the SELECT expression.

## Managing many files

Hosted setups with a database per account can run the controller, reachable on port 8093. You register files with it and it works through them, accepting at most 512 in one batch. Expect in the region of 4,700 upgrades each second when the change is light, such as adding a nullable column. Outcomes stay on record for 14 days, then expire.

## Caveats

Virtual tables need hand-written steps. Network filesystems with unreliable locking are unsupported. Rollback restores structure, not data you deliberately deleted; rely on the automatic pre-change copy for that.

## Checking your work

Seed a fixture with realistic rows for each released version and run the full chain against it in your build. Structural checks alone will not notice a conversion that turns every date into an empty string. A fixture will, and it costs only a few kilobytes per release. The `check` subcommand accepts a fixture directory for this purpose.

## Startup behavior in detail

When several processes open the same file, the first to arrive takes an exclusive lock and the others wait. After it finishes, they look again, see nothing left to do, and continue. You can set how long senogir waits before giving up, which matters on slow disks where a rebuild of a large table may take minutes.

A progress callback reports the current step and total, so a desktop program can show something better than a frozen window.

## Keeping history tidy

Old chains grow long. Once every supported installation has passed a given point, you may squash the earlier files into a single baseline. New databases start from it, and existing ones skip it because their ledger already covers that range.

## Who and when

senogir was first released in 2023 with Apache-2.0 terms. Issues are triaged weekly, and reproductions with a tiny database attached are the fastest way to a fix.
