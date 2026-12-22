---
paths:
  - "src/**"
  - "includes/class-wp-polls-blocks.php"
  - "includes/class-wp-polls-command.php"
  - "includes/class-wp-polls-api.php"
  - "includes/class-wp-polls-poll.php"
---

# Blocks, WP-CLI and REST

## The blocks

`wp-polls/poll` and `wp-polls/page-polls`, registered by `WP_Polls_Blocks` from
the metadata `bin/build` compiles out of `src/` into `build/`. **`build/` is
generated and gitignored; a checkout that has never been built registers no
blocks**, which `register()` handles by skipping rather than fatalling, so the
shortcodes keep working. `bin/test.sh` and `bin/test-e2e.sh` both build first.

**The blocks wrap the shortcodes and never replace them.** `[poll]`, `[poll=1]`
and `[page_polls]` stay registered and supported; a post holding one needs no
editing. Both entry points meet at `WP_Polls_Display::render_poll( $id, $type )`
and **neither calls the other** -- the block does not run `do_shortcode()`, and
routing it through one would make it inherit shortcode parsing it cannot
produce and break it the day anybody unregisters the shortcode.

**The feed guard lives in the shared renderer, not in the shortcode.** A dynamic
block renders in a feed too, so a guard left in `poll_shortcode()` would put a
voting form in somebody's RSS reader. The positional `[poll=1]` parsing stays in
the shortcode, being syntax a block has no way to express.

**The block name keeps the `wp-` prefix where the command and the namespace drop
it.** `<!-- wp:wp-polls/poll -->` is written into `post_content` and stays there
for the life of the post, so a collision would render another plugin's block
inside published posts -- damage in the database rather than in a shell session.

**`block_editor_styles()` exists because the editor draws the front end's markup
with none of its styles.** `.wp-polls-loading` is hidden by a stylesheet rule
rather than an attribute, so without this every poll in the editor carries a
permanent "Loading ...". Styles only, never the script: the front-end script
attaches vote handlers, and a preview that can be voted in casts real votes from
the editor. Guarded on `is_admin()` because `enqueue_block_assets` fires on the
front end too, where the conditional enqueue owns the decision -- and
`wp_add_inline_style()` appends, so twice would emit the bar variables twice.

**The front end assets are conditional, in two passes.** On
`wp_enqueue_scripts` the enqueue asks whether the request is already known to
show a poll -- the active widget, or a shortcode or block in the current post
-- and puts both assets in the head. Everything else is caught late: every
render path (`display_pollvote()`, `display_pollresult()`, `polls_archive()`)
calls `WP_Polls_Display::request_assets()`, and a `wp_footer` hook at priority
10 enqueues before core prints footer scripts and late styles at 20. The
enqueue is guarded on the style handle because both passes can run on one
request and the inline bar variables must be emitted once. A bare page carries
neither asset, and any new render path must call `request_assets()` or its
markup arrives unstyled with nothing listening to its buttons.

## WP-CLI and REST

`wp polls list|get|open|close|delete`, and `polls/v1` with three routes: read a
poll, read its result, vote.

**Both go through `WP_Polls_Poll`, and that class exists for a reason.** The
admin handler used to interleave its `$wpdb` calls with the notice markup
announcing them, so a second caller could only copy the queries -- and three
copies of "delete a poll" is three chances to forget that deleting one also
clears its answers, its vote log and the stored latest-poll id. Every method
there returns data or a boolean and prints nothing, because the three callers
disagree about what to say: a notice div, a `WP_CLI::success()` line, a JSON
body.

**The `admin-ajax.php` `polls` action is still registered and still supported.**
A theme or a cached script may be calling it, so the routes were added beside it
rather than in place of it. A test asserts the action survives; if it ever
stops, the routes have become a replacement and somebody's site has broken.

**Voting over REST takes the same `poll_<id>-nonce` the rendered form carries**,
as a `nonce` parameter, and runs the same eligibility and repeat-vote checks.
Reading is public, because a poll is public, except a scheduled one
(`pollq_active` -1): to anyone without the manage capability it is the same 404
as a missing poll, matching the front end, which never lists it.
