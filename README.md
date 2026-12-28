# Creator Upload Tracker

A free, premium single-page dashboard for creators to track **video uploads**, **store orders** and **next tasks** — in one place, with no sign-up.

**Live demo:** https://globalpickhub.github.io/creator-upload-tracker/

> Screenshot description: a navy-and-gold hero panel with a gold progress ring ("% done"), stat cards for Uploads / Orders / Next tasks with progress bars, then colorful channel sections with status pills, due-date badges and a gold-bordered Next Tasks panel. A gold "+ Add item" button floats at the bottom right.

## What it does

- **Uploads** move through `Idea → Script → Making → Ready → Uploaded` — just tap the status pill to advance.
- **Store orders** move through `New → Paid → Delivered`, with buyer and amount on each card.
- **Next tasks** live in a numbered gold panel with a one-tap done check.
- **Progress at a glance:** overall progress ring, per-section progress bars and done/total counts.
- **Due dates:** Today / Tomorrow badges, and overdue items turn red with a pulsing warning.
- **Filters:** view everything, only uploads, only orders, only tasks, or one channel at a time. Each channel gets its own color section automatically.
- **Add / edit / delete** anything from the bottom sheet. Tap a finished status again to move it back.

## Privacy & offline use

- No account, no server, no tracking. Everything is saved in your browser's `localStorage`.
- Works fully offline once loaded — or just download `index.html` and open it.
- Note: clearing your browser data clears the tracker, and data does not sync between devices.

## How to use

1. Open the live demo (or `index.html`).
2. Delete the example items, then tap **+ Add item**.
3. Pick Upload / Order / Next task, write a title, add a channel, buyer, amount or date if you want.
4. Tap a status pill whenever a video or order moves to its next step.

## Run it yourself

```bash
git clone https://github.com/globalpickhub/creator-upload-tracker.git
cd creator-upload-tracker
# open index.html in any browser — that's it
```

## License

MIT — free to use, copy and modify. See [LICENSE](LICENSE).

---

Built by [Global Pick Hub](https://github.com/globalpickhub) — useful finds, honest product demos & free creator tools.
