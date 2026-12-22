# Documentation workflow for approved NossoCR work

This file tells Claude what to do, step by step, every time a NossoCR development is finished and approved. It works together with [AGENTS.md](AGENTS.md). If the two ever disagree, AGENTS.md wins.

## 1. When this workflow starts

It starts when both things are true:

1. The development is complete (built, deployed or delivered, and checked as far as it can be).
2. The owner has approved it in chat. Approval means a clear yes to the finished result, such as "approved", "looks good, document it", "add this to the portfolio" or "agrega esto al repo".

None of these is approval on its own: delivering a result, passing tests, a screenshot, a thank-you, or the owner saying "listo" about a task step. If it is unclear whether the owner approved the result or only acknowledged a step, ask once, in one short line.

Once approved, do not wait for a separate reminder. Run the steps below and report at the end.

## 2. Preparation

1. Work in the local clone of the public repository `NikoCartin/nossocr-wordpress`. If it is missing, clone it. Run `git pull --rebase` first so the work starts from the latest remote state.
2. Re-read AGENTS.md. Its rules apply to everything written here.
3. List what was actually done since the last documented commit: changes shipped, what was tested and how, what was not tested, open items, and anything the owner has not confirmed.

## 3. Decide where it goes

- Extend the case study that already covers the area (for example the site-wide visual system, the catalog case study, or the Instagram case study). Add a section with a clear heading rather than rewriting the file.
- Create a new case study only when the work is a distinct project. Use the same structure as the existing ones.
- Update the matching row in the case-study index of README.md (focus and delivery status). Add a new row for a new case study.
- Add a preview image to `assets/` only when it helps and contains no private data. Use WebP and a short descriptive file name.

## 4. How to write it

- Credit: Nícolas Cartín Reyes (@NikoCartin) leads the work. Describe Claude's part as assisted design, copy, code or verification.
- Say what was delivered, how it works at a level a reviewer can follow, and the decisions taken and why.
- Say what was tested and how (widths, browsers, click checks). Say what was not tested (physical devices, checkout, real orders).
- Keep open items explicit, including anything the owner has not confirmed.
- Never claim conversion, revenue, traffic or performance gains without measurement.
- Do not use the em dash character (U+2014). Match the tone and structure of the existing case studies.
- Do not document experiments the owner rejected, unless the lesson is useful and the owner is fine with it.

## 5. What must never be published

Customer or order data, cookies, credentials, real nonces, production exports, prices and discount amounts, inventory values, SKU lists, barcodes, phone numbers or WhatsApp numbers, hosting identifiers and internal file paths, and raw QA records. Operational detail stays in the private maintenance repository. Brand names of products and categories are fine.

Before committing, scan the changed files and fix any hit:

```bash
git diff --cached -U0 | grep -nE '₡|\$[0-9]|SKU|wa\.me|\+?506[0-9]{7,8}|password|nonce|cookie|u[0-9]{9}' ; git diff --cached | grep -nP '\x{2014}'
```

## 6. Publish and verify

1. `git add` only the files changed for this work.
2. Commit with a short imperative title and a one-paragraph body that ends with these two trailer lines:

   ```
   Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
   Claude-Session: https://claude.ai/code/session_014VEftU7ZonVGi2usk9RhP5
   ```

3. `git push origin main`, then `git fetch` and confirm the local and remote heads match.
4. If publishing is blocked (authorization, network, conflict), do not retry in loops. Report the documentation as pending and say why.

## 7. Report to the owner

End with two or three lines: what was documented, where (file names), and the commit hash verified on the remote. List anything left pending, such as owner confirmations. Do not send ZIP files, backups or extra packages unless asked.

## 8. Boundaries

- Documenting does not deploy anything. WordPress changes are made only when the owner asks.
- The personal portfolio site (`NikoCartin/NikoCartin.github.io`) is a separate repository and is updated only when the owner asks for it, with the same approval rule. If the owner wants that to happen automatically too, they add one line here saying so.
- This workflow never authorizes real orders, payments, or unrelated site changes.

## 9. Checks for live site work (before asking for approval)

When the work changed the live site, confirm it on the plain public address with no query string (page caches can keep serving an older copy for several minutes after a purge), using both a desktop and a mobile user agent, before calling it finished.
