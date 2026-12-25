# Contributing to SmechOS

SmechOS is a fork of Fedora Rawhide: we rebuild Fedora's source packages with a
small, documented difference. It is in staging and not ready for daily use.
SmechOS is not affiliated with or endorsed by Fedora or any other upstream.

**This repository holds issues only.** Code changes go to these repositories:

| What | Where |
| ---- | ----- |
| Recipes SmechOS changes or adds | [smechos-rpm-recipes](https://github.com/Smech-Labs/smechos-rpm-recipes) |
| Unmodified Fedora recipes | [smechos-rpm-recipes-upstream-rebuild](https://github.com/Smech-Labs/smechos-rpm-recipes-upstream-rebuild) |
| SPK, the package manager | [spk](https://github.com/Smech-Labs/spk) |

The older `spk-compile` from-source build system is archived.

## Recipe changes

- Open pull requests against the `rolling-testing` branch.
- Put a package in `smechos-rpm-recipes` only if SmechOS changes or adds it.
- Keep the difference from Fedora small, explain each patch in its header and
  update the package's `PROVENANCE` file. The repository README has the layout.
- A bug that also happens on Fedora belongs upstream too.

## Filing a good issue

- Paste the actual log line or command output.
- Give exact steps, including hardware or virtual machine settings.
- Say what you already ruled out.

Search open issues first.

For a suspected backdoor or other deliberate security problem, do **not** open
a public issue. Use the
[private reporting process](https://github.com/Smech-Labs/.github/blob/main/CONTRIBUTING.md).

## Pull requests

- Reference the issue number.
- Say what you tested and how, and what you did not test.
- Sign off every commit (`git commit -s`), certifying the
  [Developer Certificate of Origin](https://developercertificate.org/).
- AI-assisted work is welcome. Disclose it with `Assisted-by: <tool and model>`.
  Only a person signs off, after reading and understanding the change.
- Write in US English and credit upstream projects.

## Privacy and attribution

Don't include real names, email addresses or other personal information
belonging to anyone else in issues or code. Contributions are attributed by
whatever name you commit under.

## License

Your contribution is provided under the license of the repository and of the
files you change.
