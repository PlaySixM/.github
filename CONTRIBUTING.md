# Contributing to SixM

Thanks for helping. SixM is in public alpha. Bug reports with clear steps, fixes to the docs, the
SDK and the example resources, cookbook recipes and resources built on SixM are all welcome. Each
repository's own CONTRIBUTING.md says exactly what it accepts and how to check a change.

## Where things live

| Repository | What it holds | Licence | Open to pull requests |
|---|---|---|---|
| [docs](https://github.com/PlaySixM/docs) | Player, hosting and scripting documentation, the cookbook, the [Lua API specification](https://github.com/PlaySixM/docs/blob/main/developers/lua-api-spec.md) | SixM Community License 1.0 | Yes, with the CLA |
| [sdk](https://github.com/PlaySixM/sdk) | Lua annotations, the offline test kit, API schemas, the UI bridge client | SixM Community License 1.0 | Yes, with the CLA |
| [resources](https://github.com/PlaySixM/resources) | Example and starter resources, server modes | SixM Community License 1.0 | Yes, with the CLA |
| [resource-template](https://github.com/PlaySixM/resource-template) | A template repository for your own resources, with a framework skeleton | MIT | Yes, with the CLA |
| [server](https://github.com/PlaySixM/server) | Installer, Pterodactyl egg, release notes and server downloads | SixM Community License 1.0 (the server binaries: the terms in each download) | Proposals, with the CLA (the files are copies from the release process) |
| [launcher](https://github.com/PlaySixM/launcher) | Windows installer and updater source and launcher releases | MPL-2.0 (installer and updater) | Yes, for the installer and updater |

The server, the game runtime and the launcher application are not open source. Issues about them
are welcome in the server and launcher repositories.

## Before you open a pull request

1. For anything bigger than a typo, open an issue or a [discussion](https://github.com/PlaySixM/docs/discussions)
   first, so nobody does the same work twice.
2. Keep a pull request to one change. Run the repository's tests (its CONTRIBUTING.md or README
   says how) and say in the pull request what you ran and what you checked on a real server or
   in game.
3. Use made-up identifiers in examples (`acme.taxi`, `s1`, `Ada`) and documentation addresses
   (`203.0.113.x`, `192.0.2.x`). Never commit keys, tokens, `sixm-data/state`, logs with account
   ids, or anything from a real player.
4. Name the origin, version and licence of any new dependency.
5. Submit only work you wrote or have the right to share. Game files, extracted game assets,
   binary plugins and leaked material are never accepted.

## Licences and the CLA

Every public repository has a licence (see its `LICENSE` file and the table above). The docs, the
SDK, the examples and the server files use the **SixM Community License 1.0**: build on SixM and
use, change and share it for anything to do with SixM, not for a different or competing platform
(the licence's own summary says it in one paragraph). The resource template is **MIT**, so a project
you start from it is yours to license as you like. `TRADEMARK.md` (in the docs, sdk, resources and
server repositories) says how the SixM name and logo may be used.

Pull requests to the docs, sdk, resources, resource-template and server repositories need the **SixM Contributor
License Agreement** ([CLA.md](https://github.com/PlaySixM/docs/blob/main/CLA.md)). A check on the
pull request asks you to sign it once, by posting the comment it names; it then covers all your
pull requests there.

## What is not accepted

- Changes that make SixM's files work without SixM, port them to another multiplayer platform, or
  get around SixM account sign-in, licensing or update-signature checks.
- Documentation of the game network protocol or the closed parts of SixM.
- Game files, extracted game assets, leaked material, binaries or code you do not have the right to
  share.

## Commit style

Short imperative subject lines ("Add a cookbook recipe for timers"), with a body when the reason is
not obvious. Maintainers squash or rebase; you do not need to tidy your history.

By taking part you agree to the [code of conduct](CODE_OF_CONDUCT.md).
