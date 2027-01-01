# Why the backup stopped

March 5, 2026. From our session "backup is red", and the backup's own log.

**In short:** the backup disk was full. Old copies were never deleted. Now it keeps 30 days, and it runs again.

## What happened

The backup stopped on March 2 and nobody noticed for three days. The log said `no space left on device`. Of 2 TB, 1.9 were copies from last year.

## What we changed

- Copies older than 30 days are deleted after each good run, never before it.
- If a backup is older than two days, a message comes to the phone.

## What we tried first

A bigger disk. It would have been full again in a year.

See also: [What is backed up, and what isn't](what-is-backed-up.md)
