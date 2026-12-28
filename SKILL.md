# Discord Community and Bot Operations

## Read the current state before changing anything

- Read the live server first, before proposing or creating anything. Other people may already have built part of what you planned, and duplicating it creates the clutter the user then asks you to clean up.

- Record which server is which by purpose and audience tier, such as inner circle, intermediate, or public, and keep nested membership rules straight, so an inner member joining the outer server is expected rather than treated as a leak.

- Treat a request to standardize one server the same way as the others as a rollout across every server in that set. Inventory each server against the pattern, apply the same structure, and report per server what differed, what changed, and what still waits on the user, such as a token only they can paste.

- Keep wording the user or their team supplied exactly as given for rules, welcome text, channel names, and announcements. Fix only the mechanical point they named, such as removing a hyphen, and show the exact text before posting it where members will see it.

- Before an audit, enumerate every Discord surface in scope and check against that list, including places you did not change. Cover server settings and profile, roles and permission overwrites with category sync, channel and thread settings, community, onboarding, server guide and rules screening, AutoMod, invites, emoji, stickers and soundboard, webhooks and integrations, installed bots and their own settings, scheduled events, forum tags, pins, and fixed posts. An audit of only the changed places, or only permissions, will miss what the user then has to point out.

- Check a pasted external design or review against the live server before applying it, because its premise about purpose or audience may be wrong, such as treating a public server as an inner one. Add only the missing parts or the priority items the user names, and keep the structure that already works instead of rebuilding to the pasted plan.

## Set up structure members can actually use

- Open the minimum channels onboarding requires and enable community features, onboarding, and the server guide together, then verify a new member's path from joining to first message instead of only checking that the toggles are on.

- Make fixed guidance short, non-duplicated, and impossible to bury. Prefer a bot-owned board or panel that reposts at the bottom after new messages, or a pinned message in a send-restricted channel, over a plain post members must scroll back to find. Verify the repost actually triggers by posting past its threshold in the real channel, because a board that never moves is a plain post with extra steps.

- Route logs only where the user asked, collating destinations against channels that currently exist and keeping their names unchanged. Report dead references and unmapped categories instead of inventing destinations, and send nothing to categories outside the named set. In log text, write a channel as its plain name plus a URL link rather than a channel mention, because a mention of a channel the reader cannot view renders as an unknown or hidden channel even for staff.

- Write embeds so they read at a glance. Say each fact once, in either the description or a field and not both, keep long text excerpted so later fields are not pushed out, and check the rendered message in the real client rather than trusting the payload.

- Where members cannot send in a channel, give them a button or panel flow that collects the input and routes the result to the right channel, such as a recruitment panel that asks for genre and party size and posts into that genre's channel. Verify the routing for every category, not only the first.

- Before overwriting a welcome or rules message, check whether the edit re-mentions members or re-notifies the channel, and say so before doing it. Prefer editing in place over delete and repost when history or timestamps matter.

- Audit invites as part of setup and cleanup. Remove unlimited or non-expiring invites that are no longer intended, keep the ones the user says to keep, and state expiry and use limits for every invite you create.

## Replace bots without losing what members use

- Inventory the old bot's live features before replacing it, including XP, ranks, auto roles, moderation, polls, recruitment, timers, logging, and welcome flows. A list of features that will stop is not a migration plan, so restore the needed ones in the new bot and name only the genuinely unrestorable ones as decisions for the user.

- Reuse the existing application and its data where the user wants continuity, such as keeping XP, and strip excess permissions such as Administrator from the reused app at the same time.

- Audit every bot's permissions and gateway intents, including third-party bots, against what its features actually need. Report each bot that holds Administrator or a privileged intent it does not use, and remove it with the user's go-ahead.

- Put any manual step, such as pasting a bot token, where the user can actually navigate to it. Hand over the exact page or file, explain each value in plain language, and confirm the route works from the surface they start on, because a path that cannot be reached by clicking through is a failed handoff.

- Follow [Project Redesign and Production Cutover](https://github.com/i-mabu/muse-skill-project-redesign-cutover) for building the replacement and [Self-Hosted Service Operations](https://github.com/i-mabu/muse-skill-self-hosted-operations) for deploying and restarting it.

## Clean up by exact identity, never by range

- List cleanup candidates by exact name and ID before deleting, covering old posts, pins, empty categories, dead panels, leftover welcome channels, and unused bots or applications. Separate what is safe to remove now from what needs a decision, and remove the safe set in full when the user approves it.

- Delete test artifacts by the exact message IDs you created and recorded, never by fetching a range or the latest N messages in a live channel. A range delete takes real logs with the test ones, and reposting them restores content with wrong timestamps.

- When a deletion or cleanup goes wrong, report the exact items affected immediately, say what record of their content survives, and offer restoration as a choice instead of silently reposting or silently leaving it.

- Retire servers and applications in the order the user names, distinguishing leaving a server from deleting it and deleting an application from merely stopping its bot. Confirm the exact list when a short instruction could cover more than they meant.

## Verify in the real server, then report what remains

- Confirm each bot feature by a real event in the real server, such as a join, a role change, a deleted or edited message, a voice join and leave, or a button press, and check the resulting message actually arrived in the right channel in the intended form. A bot that is online, has commands registered, or passed tests can still fail to send embeds or route logs. After changing one feature, such as temporary voice channels, re-verify the neighbouring features in the same bot, especially logging, because a working new feature beside silently stopped logs reads as a regression.

- Recheck the siblings after any one failure. If one bot cannot send embeds, one genre routes to the wrong channel, or one log type is missing detail, audit the same surface across every bot and server in the set before reporting it fixed.

- Report the state per server as done, waiting on the user, and remaining, with counts against the inventory, in words alongside any completion card or status label.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the custom-connector setup skill, or build a custom connector.

## Alternatives for better results

- Pilot the standard pattern on one server, get the user's reaction to the wording and layout, then roll the settled pattern out to the rest of the set in one pass.
