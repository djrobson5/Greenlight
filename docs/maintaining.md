# Maintaining Greenlight and the games that use it

Each game repository holds Greenlight as `sdk/`, a git subtree taken with `--squash`. The game's history gets one
squashed commit per update; the full history and `git blame` live here.

## A new game

```
git subtree add --squash --prefix=sdk https://github.com/djrobson5/Greenlight.git main
```

A game that already has a copy in `sdk/` removes it first (`git rm -r sdk`, commit), then adds the subtree.

## Taking an update

```
git subtree pull --squash --prefix=sdk https://github.com/djrobson5/Greenlight.git main
```

`git subtree` refuses to run with uncommitted changes. If the game's working tree has some, run it in a temporary
worktree (`git worktree add --detach <dir> main`), check the result there, then fast-forward the game's main to it.

After an update, run the SDK checks and the game's own checks, and build the game.

## Sending a fix back

SDK work can start inside any game. Commit the change to the game first, in commits that touch only `sdk/`, then:

```
git subtree push --prefix=sdk <greenlight-remote-or-path> <branch>
```

The commits arrive in Greenlight with the `sdk/` prefix taken off. Merge the branch into Greenlight's main, then let
the other games take the update.

## Game-specific code

Nothing game-specific belongs in Greenlight. A game describes itself through `app::kGame` (`GameInfo`), its config
(`config/game.toml`), its hooks in `src/game`, and the features it declares (`GameInfo::features`). Differences
between XDK builds live in `xdk/<build>/layout.toml`.

## A new XDK build

A game's config names its XDK build with `[xbe] xdk = <build>`, which includes `xdk/<build>/layout.toml`. The layout
holds the library data offsets the runtime reads, and the render state indices of the build (`RS_*`, which
`runtime/gpu/state.h` takes as `kRs*`); a state the build lacks is `-1`. After changing a layout, run
`tools/render_states.py`: it rewrites `runtime/gpu/render_states_<build>.h`, the copy SDK code built without a game
uses (`-DGREENLIGHT_STATE_XDK=<build>`, 4432 if none is named), and `--check` fails if one differs from its layout.
