# Instagram carousel run (1:07pm and 10:07pm Pacific)

Goal: post one carousel to Instagram (@snoopsroulette) through Windsor.ai with
every card that is on X but not yet on Instagram. X posts are sometimes late
(GitHub delays its scheduled runs by hours), so this run catches up on anything
an earlier run missed instead of only looking at fixed slots.

The worst outcome is a duplicate post. A missed run costs nothing, because the
next run picks up the same cards. So when in doubt, don't post.

## Steps
1. Get onto the real branch first (the clone can start on a detached HEAD):
   `git checkout main && git pull origin main`. Then load `queue/queue.json`
   and `queue/roll_counters.json`. Today = the current date in
   America/Los_Angeles.
2. Collect the backlog: every item (not a `-test` item) with `status: posted_x`,
   an `image_url`, `ig_status: pending`, and `date` within the last 3 days
   (today, or up to 3 days before). Sort by date, then slot.
   - Items with `ig_status: posted` are never posted again.
   - If the backlog is empty: it's normally because this run's X posts are
     late. Wait 5 minutes, `git pull origin main`, and check again. Try at
     most 4 times. If it's still empty, stop and report "nothing to post"
     (no commit).
3. Duplicate guard: read the account's recent posts with Windsor `get_data`
   (connector `instagram`, account `17841423906051846`, fields `media_id`,
   `media_caption`, `timestamp`, last 2 days). If any post was created in the
   last 9 hours and its `media_id` is not recorded as an `ig_media_id` in the
   queue, an earlier run posted without recording it. Do not post. Stop and
   send a push notification saying so.
4. Caption = `Roll #N`, where N = `instagram` counter + 1. Nothing else: no
   hashtags, no emojis.
5. Post with Windsor.ai `execute_action`: connector `instagram`, account
   `17841423906051846`.
   - 2 to 10 items: action `create_carousel_post`, params
     `{"image_urls": [urls in order], "caption": "Roll #N"}`.
   - 1 item: action `create_image_post` with that one image and the caption.
   - More than 10: post the oldest 10 now; the rest go on the next run.
   - Call `execute_action` once only. Never retry it, not even after an error
     or a timeout: Instagram often publishes the post even when the call
     reports a failure, so a retry makes a duplicate.
6. If the call returned a media id: set each posted item's `ig_status` to
   `posted`, `ig_media_id` to that id, `ig_roll` to N, and `ig_posted_at` to
   the current time; set the `instagram` counter to N.
   Commit "Instagram Roll #N" and push with `git push origin HEAD:main`.
   If the push is rejected, run `git pull --rebase origin main` and push
   again. The push must land: if it still fails, send a push notification
   with the error and the media id so the queue can be fixed by hand.
7. If the call returned an error or no media id: don't change the queue or
   the counter, and send a push notification with the exact error. Say that
   the post may have gone up anyway and the user should check Instagram before
   the next run. If the post did go up, the next run's duplicate guard (step 3)
   will stop it.
