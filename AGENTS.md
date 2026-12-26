# Rules for this repository

Everything here is public: files, commits, tags, release notes, and every text inside an APK. It holds `README.md`, this file and the APKs of the releases, nothing else.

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
4. Tag it `v` and numbers only, such as `v1.7`: the app compares them. Attach exactly one file, `quiet-reader.apk`.
5. Release notes say what changed for a reader, in a few generic words.
6. Commit as `Quiet Reader <noreply@quiet-reader.invalid>`, never with a personal name or address.

## If something slipped through

Deleting it is not enough, since others may have a copy. Tell the owner at once. Revoke a leaked key. Remove the release, or recreate the repository if it is in the history.
