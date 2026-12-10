# Local review and publishing guide

## Review locally

Open `profile/README.md` in a Markdown preview to review the public front page. The root `README.md` describes this repository; it is not the organization front page.

Confirm the center name, institutional affiliation, mission, and capabilities. The public contact email is vistaai@upstate.edu; confirm it remains current before publication. Replace planned resource entries with links only after opening and verifying their public destinations.

This draft intentionally contains no internal server addresses, credentials, unpublished project details, or placeholder logo.

## Save a local revision

From Terminal:

```bash
cd ~/Desktop/vista-ai-github-draft
git status
git add README.md profile/README.md PUBLISHING.md .gitignore
git commit -m "Draft VISTA-AI organization profile"
```

If Git requests an author identity, configure your chosen name and email for this repository before committing. Initialization does not require a commit.

## Publish later, only when ready

These steps are instructions for a future manual action; they were not performed during draft preparation.

1. Check whether `upstate-vista-ai` already has a repository named `.github`. If it exists, clone it separately and incorporate this draft while preserving its files and history. Do not overwrite it or force-push.
2. If it does not exist, create an empty **public** repository under owner `upstate-vista-ai`, named exactly `.github`. Do not initialize the remote with a README, license, or ignore file when following the commands below.
3. Review and commit the local files, then connect this folder to the empty repository and publish:

```bash
cd ~/Desktop/vista-ai-github-draft
git remote add origin https://github.com/upstate-vista-ai/.github.git
git push -u origin main
```

4. Visit the organization's public Overview page and verify that the profile renders correctly and its links work. This profile does not require GitHub Pages or a website deployment.

The folder can remain named `vista-ai-github-draft` on your Mac; GitHub uses the remote repository name `.github` and path `profile/README.md`.

Reference: [GitHub: Customizing your organization's profile](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile) (checked December 10, 2026).
