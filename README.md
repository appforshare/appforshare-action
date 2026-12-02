# AppForShare upload action

Upload an iOS (.ipa) or Android (.apk or .aab) build to [AppForShare](https://appforshare.io) and get an install link and
QR code page for your testers.

```yaml
- uses: appforshare/appforshare-action@v1
  id: afs
  with:
    file: app/build/outputs/apk/release/app-release.apk
    token: ${{ secrets.APPFORSHARE_TOKEN }}
    release-notes: ${{ github.event.head_commit.message }}
    fail-on: blocked
- run: echo "Install: ${{ steps.afs.outputs.url }}"
```

Flutter or React Native app with both platforms? Run `npx appforshare init` once in the repo and commit the
`appforshare.config.json` it writes (where your iOS and Android builds land, and a channel). Then leave `file` out:
one step sends the newest build of each platform.

```yaml
- uses: appforshare/appforshare-action@v1
  id: afs
  with:
    token: ${{ secrets.APPFORSHARE_TOKEN }}
    ios-release-notes: New checkout screen
    android-release-notes: New checkout screen, Android 15 fix
- run: echo "iOS ${{ steps.afs.outputs.ios-url }} Android ${{ steps.afs.outputs.android-url }}"
```

Reviewers can install a pull request straight from it: with `pr-comment: true` the action keeps one comment on
the pull request with the iOS and Android install links, their QR codes, the store readiness result and the channel,
and updates it on each run (an iOS job and an Android job fill the same comment). It uses the workflow token, so give
the job permission to write pull requests. On push and manual runs it comments on the open pull request of the
branch, if there is one. Pull requests from forks get a read only token and no secrets, so nothing is posted there.

```yaml
on: pull_request
jobs:
  android:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      # ... build the app ...
      - uses: appforshare/appforshare-action@v1
        with:
          file: app/build/outputs/apk/release/app-release.apk
          token: ${{ secrets.APPFORSHARE_TOKEN }}
          pr-comment: true
```

A channel per pull request: with `pr-channel: true` the build goes into a channel named `pr-<number>` with its own
stable link and QR code (titled "PR #12: your title" on the channel page). Each push puts the new build into the same
channel, so reviewers keep one link. The pull request comment shows the channel, and a GitHub Deployment in the
`appforshare` environment points at it. Run the workflow on `closed` too: then the action deletes the channel and
uploads nothing (the builds stay and follow your clean up rule). Pro keeps up to 50 pull request channels and Team up
to 200; past that, the one with the oldest build is deleted first.

```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened, closed]
jobs:
  android:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
      deployments: write
    steps:
      - uses: actions/checkout@v4
        if: github.event.action != 'closed'
      # ... build the app, also with: if: github.event.action != 'closed' ...
      - uses: appforshare/appforshare-action@v1
        with:
          file: app/build/outputs/apk/release/app-release.apk
          token: ${{ secrets.APPFORSHARE_TOKEN }}
          pr-comment: true
          pr-channel: true
```

Needs a Pro or Team plan. Create the token in your AppForShare dashboard under Settings, API tokens, and store it
as a repository secret. The runner needs Node 18 or newer (GitHub hosted runners have it).

An .aab is turned into one universal APK that testers can install, signed with your workspace test key or with
your own keystore if you added one under Settings, Android .aab uploads.

| Input | Required | |
|---|---|---|
| `file` | no | Path to the .ipa, .apk or .aab, or a folder (its newest build goes). Empty: the folders in `appforshare.config.json`. |
| `token` | yes | AppForShare API token |
| `release-notes` | no | Shown to testers on the install page |
| `ios-release-notes` | no | Release notes for the iOS build only |
| `android-release-notes` | no | Release notes for the Android build only |
| `channel` | no | Put the build into a channel (`beta`, `live`), created on first use. Its link always opens the newest build in it. |
| `groups` | no | Share the build with these tester groups when it is ready, comma separated (Team). |
| `testers` | no | Share the build with these tester emails when it is ready, comma separated (Team). |
| `email` | no | Email the install link to up to 5 addresses when it is ready, comma separated (Pro and Team). |
| `password` | no | Protect the install link with a password (4 to 128 characters). Pass it from a secret. |
| `fail-on` | no | `blocked`, or `review` (also fails on blocked): fail the step on the store readiness check. The build stays uploaded and its link works. |
| `check` | no | `true`: check the build on the runner before the upload (store readiness, why a phone would refuse it, Security scan counts; the file is not sent for this) and fail the step without uploading when the result is `blocked`, or `review` with `fail-on: review`. Output `check`. |
| `pr-comment` | no | `true`: one comment on the pull request with install links, QR codes, store readiness and channel, updated on each run. Needs `pull-requests: write`. |
| `pr-channel` | no | `true`: the build goes into the channel `pr-<number>` of the pull request, with a GitHub Deployment; on `closed` the channel is deleted and nothing is uploaded (Pro and Team). Needs `deployments: write` for the deployment. |
| `github-token` | no | Token for the pull request comment and deployment, default the workflow token |
| `api-url` | no | API origin, default `https://appforshare.io` |

| Output | |
|---|---|
| `url` | Install link |
| `slug` | Share code of the build |
| `readiness` | Store readiness status: `ready`, `review`, `blocked` or `unknown` |
| `channel-url` | Stable link of the channel, when `channel` is set |
| `ios-url` | Install link of the iOS build, when one run sent both platforms |
| `android-url` | Install link of the Android build, when one run sent both platforms |
| `pr-comment-url` | Link to the pull request comment, with `pr-comment` |
| `check` | Result of the check before upload (`ready`, `review` or `blocked`), with `check: true` |

The store readiness check is guidance about current App Store and Google Play rules, not a promise of approval.
More examples: https://appforshare.io/docs/ci

MIT license.
