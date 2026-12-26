# Rules for this repository

Everything here is public: files, commits, tags, release notes, and every text inside an APK. It holds `README.md`, this file, the release workflow and the APKs of the releases, nothing else.

## Never publish

- **Personal details** of the owner or anyone else: names, email addresses, places, employers, other accounts or repositories, device names, local paths, IP addresses.
- **Keys**: the signing key and its password, API keys, tokens. The app's source stays private because the signing key lies next to it.
- **Reading habits**: titles, authors, links, genres, tags, searches, bookmarks, progress or pictures of any story that someone really reads. This includes examples and hints in the app.
- **Traces of the work**: chats, prompts, logs, crash reports, test data, or why a change was made and for whom.

Examples are invented and generic. Screenshots show only invented stories from the test server. If in doubt, leave it out and ask the owner in private.

## Before each release

1. Build the release APK, not a test build.
2. Read every text in it, and search for the owner's details. Keep that list of words out of this repository.

       unzip -q quiet-reader.apk -d apk
       find apk -type f ! -name '*.woff2' -exec strings -a {} + -exec strings -a -el {} + | sort -u

3. Check the certificate against the README. Android refuses an update signed with another key.
4. Raise the version. It is numbers only, such as `1.7`: the app compares them.
5. Commit the APK as `quiet-reader.apk` on top of `main`, and push that commit to a branch `release/<version>`, never to `main`. The commit message becomes the release notes: what changed for a reader, in a few generic words.

The workflow does the rest: it checks the certificate, tags `v<version>`, publishes the release, deletes the branch, and deletes all releases and tags but the newest 10. Its log is public too.

## Commits

Commit as `Quiet Reader <noreply@quiet-reader.invalid>` and push. Don't edit files or merge pull requests on github.com: that writes the account's name and address into the history.

## If something slipped through

Deleting it is not enough, since others may have a copy. Tell the owner at once. Revoke a leaked key. Remove the release and its tag, or recreate the repository if it is in the history.
