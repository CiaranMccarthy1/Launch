# Launch

[Launch](plugins/launch/skills/launch/SKILL.md) is an agent skill with on-demand references for startup validation, fundraising, and execution.

## Claude Code

From a local checkout, run:

```sh
claude plugin marketplace add .
claude plugin install launch@ciaran-launch
```

Once these files are pushed and the repository is accessible, replace `.` with `CiaranMccarthy1/Launch`. Invoke `/launch:launch` inside Claude Code. See the [Claude Code marketplace guide](https://code.claude.com/docs/en/plugins/create-marketplace).

## Codex

Open the repository in Codex desktop and install **Launch** from the **ciaran-launch** marketplace in the Plugins Directory. The repository uses the supported Claude-compatible marketplace location. Once the files are hosted, you can also add the marketplace by repository slug through the **Add plugin marketplace** picker. Start a new task after installation and invoke `$launch`. See the [Codex packaging guide](https://developers.openai.com/plugins/build/plugins).

## npm

Run `npm pack` from the checkout to build the installable tarball. Install it with `npm install /path/to/ciaranmccarthy1-launch-1.1.0.tgz`. After a maintainer with access to the npm scope publishes the release, use `npm install @ciaranmccarthy1/launch`.

The installed package includes the skill, both plugin manifests, and the marketplace catalog. Use the installed package directory as the local marketplace root, or copy its entire `plugins/launch/skills/launch` directory into your agent's skills directory.

Publishing to npm and submitting to the official Claude and OpenAI directories are separate release steps. The repository marketplace can be used without an official directory listing.
