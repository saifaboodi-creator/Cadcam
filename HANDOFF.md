# Handoff — CAD/CAM in Dentistry (book)

Last updated: 2027-01-01. Read `CLAUDE.md` first, then this file, then `PROGRESS.md`.

## Where the book stands
- 20 chapters, all **Draft 2 (reviewed)**. 486 references, 57 figures, 62 tables.
- An independent review of every chapter (2026-11-22) found 540 problems (1 critical, 85 major, 454 minor). The author approved all of them and all were applied. Reports are in `reviews/NN-review.md`, each finding marked "Y — Done"; each chapter's notes file has a "## Review 2026-11-22" section.
- 39 inline **[UNVERIFIED]** marks remain (Ch 14: 12, Ch 1: 8, Ch 3: 4, Ch 4/11/20: 3 each, Ch 2/5: 2 each, Ch 10/16: 1 each). Each is listed in its notes file. These are the claims the abstracts could not confirm.
- `python3 -I tools/check_chapter.py --all` passes (citations match reference lists; counts match `PROGRESS.md`).
- Latest PDF: `build/CADCAM-in-Dentistry-Draft.pdf`, 228 pages, 3.07 MB. In Google Drive (Cadcam folder, ID `1KYAveZ_B75_WVq8y0eUiBkKsMdtvc9Y1`) as `CADCAM-in-Dentistry-vs6-part1.pdf` (pp. 1–114) and `-vs6-part2.pdf` (pp. 115–228). The next upload is **vs7**.
- 2027-01-01: four articles from the author's Google Sheet added to Ch 7, 11 and 19 (see `PROGRESS.md`).

## Next phase: author review
The author (Saad) reads and corrects. For each correction: fix it, run `renum.py`, let the hook check pass, and add a one-line rule to "Lessons from the author" in `CLAUDE.md` if it applies book-wide.

## Open items for the author
1. **The 39 [UNVERIFIED] marks:** keep, remove the claim, or confirm from the full text.
2. **Ch 3, ref 12 subtitle:** PubMed truncates it. The committee name was taken from refs 9 and 14 (same series). Check at proofs.
3. **Ch 1–5 reviews were less independent:** one agent ran the three checks and the filter itself. Ch 6–20 had three separate checker agents and a separate filter. Offer a stricter rerun if wanted (about 20 agents).
4. **Renumbered references:** Ch 1, 3, 4, 5, 7, 9, 11, 13, 14, 19 and 20. Old → new maps are in the notes files. Older notes sections still use the old numbers.
5. **Ch 19:** "one of the most widespread" CAD/CAM applications is still uncited (listed as general description in the notes).

## Recurring work
- **Quarterly literature update:** follow `UPDATE-PROCEDURE.md`. The last update was 2026-11-17, so the next is due about **2027-02**. It runs in the dedicated session "CAD/CAM book — quarterly literature updates" (Cadcam environment), which a scheduled task messages every 3 months. The author gave standing approval for it to commit and push.
- **New PDF version:** `/build-book` (rebuild, check, save to Drive as vsN+1).

## Practical lessons from earlier sessions
- **Reviews:** subagents cannot start their own subagents. To run `/review-chapter` as designed, the lead session launches the 3 checker agents (findings to scratch files), then 1 filter agent that writes `reviews/NN-review.md`.
- **Applying fixes in parallel:** one agent per chapter is safe, since chapters are separate files. Agents must not commit or edit `PROGRESS.md`; the lead commits each chapter when its agent finishes. The stop hook complains about uncommitted files while agents are still working; don't commit half-edited chapters.
- **PubMed:** use the PubMed connector. The NCBI E-utilities fallback returned empty results from the cloud container on 2026-11-22.
- **Drive upload limit:** about 3.0 MB per file. `build_pdf.py` compresses losslessly (needs `pikepdf`); if still over 3.0 MB, run `tools/split_pdf.py` and upload both parts.
- **Git:** push to `claude/cad-cam-dentistry-book-5d2foe` only. If a push is rejected, fetch and merge; other sessions also push to this branch. Force-push and hard reset are blocked.
- **New container:** `pikepdf` may need `pip install pikepdf` before building the PDF. Untracked build outputs (split PDFs, figure previews) do not survive a container change.
