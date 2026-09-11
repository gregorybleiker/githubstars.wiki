# Privacy Policy — Star Overlay for GitHub

_Last updated: 11 September 2026_

## Summary

The extension collects nothing, sends nothing to its developer, and contacts
exactly one server: `api.github.com`.

## What the extension does

When you press its keyboard shortcut, the extension reads the links on the page
you are looking at, picks out the ones addressing a GitHub repository, and asks
the public GitHub API how many stars those repositories have. It draws the
result on the links.

Until you press the shortcut, it does not read the page, make any request, or
observe anything.

## What is sent, and to whom

The only outbound requests are to `https://api.github.com/repos/<owner>/<name>`.
Those requests contain the repository name and, if you configured one, your
GitHub personal access token. Nothing else — no page URL, no page content, no
identifier of you or your browser.

Requests to GitHub are subject to
[GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement).

There is no analytics, no telemetry, no error reporting, no advertising and no
third-party service of any kind.

## What is stored, and where

Everything is kept in your browser's local extension storage
(`chrome.storage.local`) on your own device. Nothing is synchronised to other
devices and nothing is uploaded.

| Stored | Why |
| --- | --- |
| Your settings | To remember how you configured the extension |
| Star counts, fork counts, language and description of repositories you looked up | To avoid re-requesting the same repository, which would exhaust the GitHub API limit |
| Your GitHub personal access token, if you added one | To authenticate the requests above and raise your API rate limit |

The token is stored in local storage specifically so that it is *not* copied to
your other devices by Chrome profile sync. It is used for one purpose: the
`Authorization` header on requests to `api.github.com`.

No history of the pages you visit is stored. The cache is keyed by repository
name only and says nothing about where you saw the link.

## Deleting your data

- **Cached counts:** Options page → *Clear cached counts*.
- **Token:** Options page → clear the token field → *Save*.
- **Everything:** remove the extension. Chrome deletes its storage with it.

You should also revoke the token itself at
<https://github.com/settings/tokens> if you no longer want it to exist.

## Children

The extension is a developer tool, is not directed at children, and collects no
personal data from anyone.

## Changes

Any change to this policy will be published at the same address, with the date
at the top updated.

## Contact

<!-- Replace with the address you want listed on the Chrome Web Store. -->
Questions about this policy: `gregorybleiker@gmail.com`
