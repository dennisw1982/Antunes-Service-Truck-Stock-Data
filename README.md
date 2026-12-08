# Truck Parts Tracker

A web page for tracking parts on the Chicago, Philadelphia and Orlando service trucks. It runs on GitHub Pages, and every change is saved back into `data.json` in this repository.

## Files

| File | What it is |
|---|---|
| `index.html` | The tracker page |
| `data.json` | Truck stock, Min/Max levels, restock orders and recent activity. The page reads and writes this file. |
| `catalog.json` | The 11/02/2026 price list, used to fill in descriptions when adding parts |

Starting data: on-hand counts from the 12/8/2026 inventory report, with Min/Max levels from Oct 2025 – Sep 2026 usage and a monthly restock.

## Put it on GitHub Pages

1. Create a repository (for example `truck-tracker`) and upload the three files to the top folder.
2. In the repository, go to **Settings → Pages**. Under **Build and deployment**, pick **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
3. After a minute or two the page is live at `https://<your-account>.github.io/truck-tracker/`.

**Privacy:** on a public repository, anyone with the link can see the page and `data.json`, including list prices. To keep it inside the company, use a private repository. Publishing Pages from a private repository needs a paid GitHub plan (Pro, Team or Enterprise), and on GitHub Enterprise Cloud you can limit the Pages site to members of your organization.

## Let people make changes

Anyone can open the page and look. To save changes, each person needs a GitHub token:

1. On GitHub, go to **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Under **Repository access**, pick **Only select repositories** and choose this repository.
3. Under **Permissions → Repository permissions**, set **Contents** to **Read and write**.
4. Generate the token, then open the tracker, click **Settings**, paste it in, enter your name, and click **Test connection**.

The token is stored only in that person's browser. **Forget token** in Settings removes it.

## How saving works

- Changes show up on the page right away and are kept in your browser until you click **Save to GitHub**. The bar under the tabs shows how many changes haven't been saved.
- When you save, the page loads the latest `data.json` and re-applies your changes to it before saving. If two people save around the same time, neither one's changes are lost.
- Each save is a commit, so the repository's commit history is a full record of every change. You can roll back to any earlier version there.
- Without a token, you can still click **Download data.json** and upload that file to the repository by hand.

## Updating from a new inventory report

To reset all counts from a new inventory report, ask Claude to build a new `data.json` from it, then upload it in place of the old one.
