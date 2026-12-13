# POCHOIR submissions

Public inbox for [POCHOIR](https://46corentin.github.io/pochoir/) — one prompt, many faces.

- **Submit a face:** open your POCHOIR link and press "Submit to feed". It opens a new issue here with everything filled in; just press Create.
- **Request removal:** use "Request removal" at the bottom of the POCHOIR feed, or open an issue titled "Removal request" with the artwork's id or link.

Issues here are public. Each submission is reviewed and, once approved, published to the feed automatically within a few minutes; you'll get a comment on your issue. Removing an artwork takes it out of the feed, but copies that already exist (Git history, forks, caches, saved links) cannot be fully removed.

Submissions and removal requests are plain issues whose text is prefilled by the site. Keep blank issues enabled and don't add issue forms here.

## Publishing (maintainer)

The workflow `.github/workflows/publish.yml` publishes submissions to `data/feed.json` in the site repository, `46corentin/pochoir`. That push runs the site's tests and redeploys it.

**To approve a face:** open the issue, check the preview link, and add the **approved** label (a single tap in the GitHub app: Labels → approved). Within about two minutes the workflow:

1. validates the artwork as strictly as the website does (protocol version, encoded data, consent box still ticked);
2. adds it to the feed as `issue-<number>`;
3. comments on the issue, labels it **published** and closes it.

If the submission is not valid, it comments with the reason, adds the **invalid** label and leaves the issue open, and the feed doesn't change. Only the repository owner's label counts: if anyone else adds **approved**, nothing happens. Approving an issue that is already in the feed does nothing except comment. Removal requests are still handled by hand (see the site README).

The run is listed under the **Actions** tab, with its output if something fails.

### One-time setup: the site token

The workflow runs here but writes to the private site repository, so it needs a token for it. Do this once:

1. Open <https://github.com/settings/personal-access-tokens/new> (GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token).
2. **Token name:** `pochoir-publisher`. **Expiration:** your choice (for example 1 year; set a reminder to renew it).
3. **Resource owner:** `46corentin`. **Repository access:** *Only select repositories* → `46corentin/pochoir`.
4. **Permissions → Repository permissions → Contents:** *Read and write*. Leave everything else as it is (Metadata: read-only is added automatically).
5. Press **Generate token** and copy it.
6. In this repository, open **Settings → Secrets and variables → Actions → New repository secret**. **Name:** `POCHOIR_SITE_TOKEN`, **Secret:** paste the token, then **Add secret**.

The token can only change the contents of `46corentin/pochoir`. It is not visible to anyone, including people who open issues here: workflows triggered by issues run only the workflow file on this repository's default branch.

When the token expires, publishing fails with an error in the Actions tab; generate a new one the same way and update the secret.

The labels **approved**, **published** and **invalid** must exist (they do). If you rename the site repository or move the site, update `SITE_REPOSITORY` and `SITE_URL` at the top of the workflow.

### Fully automatic publishing (optional)

To publish every submission as soon as it is opened, without review, go to **Settings → Secrets and variables → Actions → Variables → New repository variable**, name `AUTO_PUBLISH`, value `true`. Delete the variable to go back to approval mode.

In automatic mode anything valid is published immediately, so you'd remove unwanted faces after the fact. Removal requests and other issues that aren't submissions are ignored by the workflow.
