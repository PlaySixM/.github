# Contributing to SixM

Thanks for helping. SixM is in public alpha, so bug reports with clear steps are the most useful
contribution right now, followed by fixes to the docs, the SDK and the example resources.

## Where things live

| Repository | What it holds | Open to pull requests |
|---|---|---|
| [docs](https://github.com/PlaySixM/docs) | Player, hosting and scripting documentation, the cookbook | Yes |
| [sdk](https://github.com/PlaySixM/sdk) | Lua annotations, the offline test kit, API schemas, the UI bridge client | Yes |
| [resources](https://github.com/PlaySixM/resources) | Example and starter resources, server modes | Yes |
| [resource-template](https://github.com/PlaySixM/resource-template) | A template repository for your own resources | Yes |
| [server](https://github.com/PlaySixM/server) | Installer, Pterodactyl egg, release notes and server downloads | Proposals (the files are copies from the release process) |
| [launcher](https://github.com/PlaySixM/launcher) | Windows installer and updater source (MPL-2.0) and launcher releases | Yes, for the installer and updater |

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

Several repositories do not have a licence yet (see each `LICENSE` file). Until one is published,
maintainers treat pull requests there as proposals and may ask you to agree to the proposed
licence before merging.

## Commit style

Short imperative subject lines ("Add a cookbook recipe for timers"), with a body when the reason is
not obvious. Maintainers squash or rebase; you do not need to tidy your history.

By taking part you agree to the [code of conduct](CODE_OF_CONDUCT.md).
