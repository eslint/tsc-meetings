# 12/10/2026 ESLint TSC Meeting Transcript

**nzakas:** Howdy!

**fasttime:** Hi 👋

**nzakas:** I think it'll just be us today

**nzakas:** Pulling up last meeting's notes

**fasttime:** Yes

**nzakas:** Followups: Me to open an RFC about changing how `ecmaVersion` works. That is complete.
 * 👍 @fasttime

**nzakas:** And there was a note about setting up the Astro Triage Bot in `eslint/css` and I've not had time to look into that.

**fasttime:** We can leave that for the next meeting.

**nzakas:** I'll probably leave that until next year given the holidays
 * 👍 @fasttime

**nzakas:** All right, let's start with statuses.

I've spent time on a bunch of RFCs:
- TypeScript parser
- `ecmaVersion` change
- Async rules and parsers

I also finished up work on the Docker plugin.
 * 👍 @fasttime

**fasttime:** I've been mostly busy reviewing issues, PRs, and RFCs.

**nzakas:** RFC Duty:
This week - @fasttime 
December 14 - @mdjermanovic 
December 21 - @nzakas 

I think this schedule is a bit TBD due to holidays and other absences, so we can see how things evolve.

**fasttime:** Sounds good. I should be available in emergency during the holidays if someone works on an RFC in that time.
 * 👍 @nzakas

**nzakas:** Then let's talk availability. I'll be mostly offline December 15-25 but can be available the week of December 21 for emergencies if necessary.

**fasttime:** I will be offline probably on 24-26, so the next TSC meeting should be postponed.

**nzakas:** I was just thinking the same thing. The next TSC meeting is scheduled for December 24, so let's skip it and the release that week? Resume January 7?
 * 👍 @fasttime

**nzakas:** Okay, we've agreed to skip the next TSC meeting and release.

**nzakas:** Let's jump into it, we've got a lot to cover today

**nzakas:** First item: https://github.com/eslint/eslint/issues/21592

**nzakas:** **TSC Summary:** This issue proposes adding two new methods to `SourceCode`:
1. `isReachable(node)` - returns true if the node is reachable via code paths.
2. `isEndReachable(node)` - returns true if the flow can continue past the end of the given node.

  The intent here is to remove the need to interact with code path segments directly so that we can (hopefully) rework them in the future. This change would also reduce memory usage in rules rewritten to use them.

 **TSC Question:** Shall we accept this proposal?

**fasttime:** I think that makes sense, so third-party rules will be able to use the logic we have in ESLint without rewriting it. I'd be in favor 👍
 * 👍 @nzakas

**nzakas:** We've agreed to accept this proposal.

**nzakas:** Next item: https://github.com/eslint/eslint/issues/21430

**nzakas:**
- **TSC Summary:** This issue proposes replacing `file-entry-cache` (currently 1.6 MB dependency) with a custom in-house version. We use only a tiny fraction of the functionality, which basically just uses `flatted`-formatted data in a JSON file. It's possible to replace this with custom code that does the same thing.
- **TSC Question:** Shall we accept this proposal?

**nzakas:** After looking at the prototype, I'm in favor. 👍

**fasttime:** The idea sounds goods. I remember that @mdjermanovic looked closely into upgrading `file-entry-cache`, so maybe he could say more.

**fasttime:** I'd be fine with that change.

**nzakas:** Here's the upgrade PR: https://github.com/eslint/eslint/pull/20801 back in September

**nzakas:** Okay, we've agreed to accept this issue pending @mdjermanovic review.
 * 👍 @fasttime

**nzakas:** That's it for "tsc agenda" items. There's one "tsc waiting":
https://github.com/eslint/eslint/issues/21618

This is from me to you -- it seems like Renovate should have automatically updated cross-spawn, so I wanted to check with you on the status of Renovate automerge (even though, in this case, I don't see any pending or past PRs for this dependency).

**fasttime:** Yes, I checked that earlier. `eslint` has a Renovate config that's a bit different from what we have in other repos, and it doesn't bump minor releases automatically. I can take a look to fix that.
 * 🙏 @nzakas

**nzakas:** Okay, we've resolved this with an action item for @fasttime to investigate the Renovate config for the main eslint repo.

Other than that, the Renovate automerge work is complete?

**fasttime:** I think so. Most Renovate PRs are still being merged manually, probably because they clutter the board, but Renovate can also merge them, and it did in many cases.
 * 👍 @nzakas

**nzakas:** Sounds good. Next item:

> Agenda item: Our reserves have now dipped below $100,000 for the first time in many years. If nothing else changes, that means 2027 will likely be the last year we can continue paying people at the current rates. I think we need to make a big fundraising push, including a blog post, banners across the website and docs site, and asking everyone to continually post on social media. I'd like to set a target of $20,000 a month and show our progress towards that on the web sites.

**nzakas:** Especially during the holiday season where people are feeling more charitable, I think it's a good time to do this.

**fasttime:** I'm totally in favor of this. Are you thinking to start in this year before the holidays?

**nzakas:** Yes, next week
 * 🎄 @fasttime

**nzakas:** Okay, we've agreed to move forward with this. I'll take the action items to create the banners and blog post.

**fasttime:** Thanks!

**nzakas:**
> Agenda item: I recently posted the ESLint Modernization Plan. Shall we adopt this as our roadmap going forward?

**nzakas:** Mostly just for the record as I'm assuming we want to move forward with this. 😄

**fasttime:** Of course! 👍

**nzakas:** Okay, we've agreed to adopt the modernization plan as the official roadmap.

**nzakas:** Last one:
> Agenda item: The Docker plugin is ready for review and has been waiting for approvals to get everything merged. Shall we finish the review process and publish it?

**nzakas:** I've reviewed each PR manually and am comfortable with everything at this point.

**nzakas:** Just need 👍 on each PR so I can merge the whole stack.

**fasttime:** I already reviewed and approved the first three PRs. I can approve the other ones after the meeting.

**nzakas:** Thanks! We've agreed to finish the review and publish `@eslint/docker` 🎉

**nzakas:** That's all we have on the agenda. Any other topics you'd like to discuss?

**fasttime:** Not this time.

**nzakas:** Okay, let's talk about the release. Are you available to do it tomorrow?

**fasttime:** Yes, I can do tomorrow's release.

**nzakas:** Thanks!

**fasttime:** We have a change pending release in `eslint-scope` as well.

**nzakas:** Ah good call. That's a performance improvement so I think we should release it.

**fasttime:** I already tested it with `eslint` and it passed the tests, so I think it's fine to release it tomorrow. Nothing else I think.

**nzakas:** Sounds good. Okay, I think we're done for today. Thanks!

**fasttime:** Thanks!
