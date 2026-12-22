---
paths:
  - "tests/**"
  - "bin/test*.sh"
  - "phpstan*"
  - "uninstall.php"
  - "includes/class-wp-polls-install.php"
  - "includes/class-wp-polls-options.php"
---

# Migrations and tests

## Migrations, and why they are tested through a browser

`WP_Polls_Install::upgrade()` hangs off `init` at priority 5, because activation
hooks do not fire on a plugin update — the usual reason a migration never runs
at all — and because an automatic background update runs on cron, which never
fires an admin hook.

**The upgrade takes a lock before it does anything**, because running on `init`
means running on front-end requests: two visitors arriving together would
otherwise both work through the same migration. Be accurate about what that
buys, because the obvious claim is wrong — it is *not* protecting against one
request writing stale values over another's finished migration. `get_option()`
serves autoloaded rows out of the `alloptions` snapshot, loaded once per request
in a single query, and every row this migration reads and writes is autoloaded,
so each request sees a self-consistent view and any two of them compute the same
result. What the lock buys is that the work happens once instead of twice. The
lock is an `add_option()` row because the unique key on `option_name` is the
only atomic thing available on a site with no persistent object cache;
`wp_cache_add()` succeeds in every request on such a site and would protect
nothing. An abandoned lock times out rather than stranding the site on the old
schema for good.

A current site pays nothing for it: the gate reads the version markers and
returns before the lock is reached.
Three separate things happen on that path and `tests/e2e/upgrade.spec.js` covers
each:

* thirty-odd `poll_*` rows fold into one, including the WP-Stats toggle this
  plugin used to read out of a shared row;
* the two result templates are replaced outright, because the bar's markup,
  class names and stylesheet changed together — a template still holding the old
  single `div.pollbar` renders an invisible bar;
* the inline `onclick="poll_vote(%POLL_ID%)"` handlers in the two footer
  templates become `data-poll-*` attributes.

That last one is why the browser test exists at all. Whether the rewrite
produced something that still *works* is a question about a browser: the test
asserts no inline handler survives on the rendered control, then votes through
it and waits for the results to swap in. A row-level assertion would say the
same thing about a template that no longer votes.

Two rules the fixtures follow. **Read rows raw** — `WP_Polls_Options::all()`
merges over the defaults, so it cannot tell a written row from an absent one,
which is the state a migration that read, deleted and never wrote leaves behind.
And **a scalar legacy row reads back as a string**: `poll_close` comes out of
`wp_options` as `"0"` whatever was written, while the rows that were arrays keep
their types. Every reader casts; a test asserting the integer is asserting
something untrue of every install.

## Tests

`bin/test.sh` runs PHPUnit, `bin/test-multisite.sh` the network pass, and
`bin/test-e2e.sh` the Playwright suite. **Run them rather than trusting a note
about their last result** — CI is the authority, and this file cannot be.

**Static analysis.** `composer analyse` runs PHPStan at level 8 over the main
file, `uninstall.php` and `includes/`, and CI fails on anything it reports.
`phpstan-baseline.neon` holds the errors that already existed when the analysis
was switched on — a new one fails the build, and a fixed one leaves a stale
entry that PHPStan names and that gets deleted rather than regenerated around.
Regenerating the whole baseline to make a run green is the one thing the file
exists to prevent. `phpstan-stubs/constants.stub` declares only the constants
the main file computes with a function call, which PHPStan will not call to
find out; never a literal it already defines, because that is a second copy of
the version string.

`test-upgrade.php` and `test-migration-schema.php` are separate on purpose —
the option fold-in and the table work fail differently. `test-vote-guards.php`
covers the five `check_method` branches.
