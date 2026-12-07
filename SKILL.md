# Zhihu Operations

## When to use this skill

- Use this skill to operate a Zhihu account in the web browser, covering the daily check-in, answering questions, commenting, and submitting stories to Zhihu Yanxuan.

- Follow the methods here because both workflows were verified end to end on a real account in late 2026, the daily routine first and the Yanxuan editor workaround after repeated failures.

## Stop conditions and approval

- Check the login state before doing anything else, and report what the page actually shows.

- Stop at once when the NetEase Yidun slider captcha appears, the login has expired, the platform warns about frequent operations, or any security warning shows up. Report the block and let the account owner handle that step in person. Never bypass a captcha or a login check.

- Get the account owner's approval for each batch before publishing anything. Approval covers only the exact text the owner saw, and a changed draft needs fresh approval.

- Never carry an approval forward to a later batch or a later day.

## Account safety rules learned the hard way

- Never run a fixed daily quota of answers or comments at an even cadence. In one real case the account was flagged for bulk AI generated content and related posts were marked or folded, and the fixed quota plus templated wording plus the same domain link in every answer was the fingerprint that gave it away.

- Write only what the account owner actually knows, and label opinion as opinion and speculation as speculation. Never invent experience the account owner does not have.

- Disclose AI assistance honestly where the platform asks, and never study how to evade detection.

- Vary the wording from answer to answer, and never reuse one template across a batch.

- Mention a tool or product only inside an answer that genuinely answers the question, and verify that tool on its live page before writing about it.

## Daily routine

- Open Zhihu and confirm the account is logged in before starting any task.

- Do the creator check-in and confirm the page shows it as done for today before counting it.

- Read the latest local record and the previous daily report before assigning any number, then continue the numbering from the last verified item. If you run a numbered series, such as product promotion answers, keep its numbering separate from ordinary answers.

- For a product promotion answer, pull your own site sitemap first, open the product page, and verify the product name and what it does on the live page before drafting.

- Show the account owner the exact draft text and publish only after that batch is approved.

- Verify every publish by reopening the question and confirming the answer count went up by one and the new answer is visible. A publish click without this check does not count as published.

- Scan the thread for your existing comments before commenting, so the same point never gets posted twice.

- Verify every comment by reopening the thread and confirming the comment is visible.

- Close with a daily report that lists the check-in state, each published item with its number and its verified count change, the verified comments, anything blocked and why, and the next number to continue from. Report effect numbers such as reads and likes separately from output counts such as items sent.

## Yanxuan story submission

- Prepare the full text locally before opening the editor, and check the length first. Story short submissions need at least 8000 characters by the platform count, and the platform count includes punctuation and spaces, so it differs from a local Chinese character count.

- Never type or fill the Yanxuan editor section by section. That route fake saves, the editor shows the text and the draft claims to be saved, and a reload then leaves only the last section. This failure reproduced twice in testing.

- Stage the full text in a Zhihu column draft first, because the column editor saves text reliably.

- Select all of the text in the column draft and copy it, then paste it into the Yanxuan editor in one single paste.

- Save the Yanxuan draft, reload the page, and verify the first and the last sections are both present. If either one is missing, stop and repeat the staging route instead of submitting a broken draft.

- Fill the signing application in this order. Set the paywall cutoff to not set for now unless the account owner decides otherwise. Enter protagonist names separated by Enter, at most 5 names. Write the protagonist persona in at most 50 characters in the X VS Y format.

- Submit only after the reload check passes, then record the work title, the manuscript ID, the submission time, and the status the page shows.

- Report the outcome honestly. A submission is not a signing, and a rejection gets reported with the platform reason word for word.

## Websites

- [Zhihu](https://www.zhihu.com/) for all account operations in this skill. Carry the exact approved text into the browser task, and verify each result on the page itself rather than trusting a success message.

## Available connectors

- If your agent host supports skill or connector discovery, search for browser automation or MCP connectors first.

- If no built-in connector fits, use a standard Web/Browser MCP server or an authorized browser automation tool configured in your own environment, rather than hardcoding host-specific paths.

## Alternatives for better results

- When the web editor blocks a step that only a real paste can finish, prepare the full text locally and let the account owner paste it once in the Zhihu app, then resume the verification steps in the browser.

- When the login state is uncertain, spend the first minutes of the session browsing the logged in feed and the creator center, so a lost session surfaces at the start instead of in the middle of a publish.
