# Video evidence on GitHub

Record the action and its visible result on the revision under review. Use test data and start after authentication. Inspect the clip, including audio, for private content. Disclose edits and preserve real timing when timing is the claim.

Use the project's PR tools. When using the [GitHub CLI extension](https://github.com/github/gh-pr-artifact), set `pr` to the PR URL and `sha` to the full tested commit. Confirm it matches the current PR head. Run `gh pr-artifact list "$pr"` and choose a stable `journey` name. Reusing your own artifact name updates it.

Set `summary` to a Markdown file describing the observed result, environment and limits. Set `clip` to the reviewed video path. The CLI appends the player URL.

```sh
gh pr-artifact publish "$pr" --commit "$sha" --name "$journey" \
  --body-file "$summary" --attach "$clip"
```

Check the exit status. The document can be created even if the attachment fails. Use the returned artifact number for `number`.

```sh
gh pr-artifact view "$pr" "$number" --json url,commitOid,body
```

Match `commitOid` to `sha`. With repository access, play the attachment in `body` or compare its downloaded bytes with the reviewed clip. Link the artifact's `url` beside the claim in the PR description and read it back.

If upload or verification fails, inspect the saved version before retrying. Reuse the same artifact for a correction. Keep the gap visible until the video is verified. After a push, recheck the affected journey before claiming evidence for the new head.
