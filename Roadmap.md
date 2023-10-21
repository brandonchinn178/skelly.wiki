When things have settled, convert these into issues

MVP:
* [ ] `skelly clean`
* [ ] `skelly build`
    * Build third-party deps with Cabal build (shim)
    * Dependencies with syntax: `>= 1 && < 2`, `1.2.3` (pinned version)
    * Lock file
* [ ] `skelly run`
* [ ] `skelly install`
    * Install executables to `~/.local/bin/`
* [ ] `skelly test`
    * Built-in test framework
* [x] `skelly add`
* [ ] GHC options

V1:
* [ ] Implement TOML in Haskell
* [ ] Workspace support (i.e. monorepos)
* [ ] `skelly remove` to remove dep
* [ ] `skelly doc`
* [ ] `skelly sdist`
* [ ] `skelly fmt` - bless fourmolu with specific config
* [ ] Specify dep from git repo
* [ ] `_.hs`
    * `import Foo.Bar` will first look for `Foo/Bar.hs`, then `Foo/Bar/_.hs` if it doesn't exist
    * See if we can use a frontend plugin for this
    * Will be useful with the test framework: `Foo/Bar/_.hs`, `Foo/Bar/_.spec.hs`
* [ ] `skelly gc`: garbage collect unused build artifacts
* [ ] Add `lib.modules`
    * Default: `[{ pattern = "*", type = "exposed" }]`
    * Allows hiding modules like `{ pattern = "Foo.Bar.*", type = "hidden" }`
    * Algorithm: module matches closest pattern
        * Get all patterns that match module name
        * Choose the pattern with fewest number of components matched by the wildcard

V2:
* [ ] `skelly bench`
* [ ] User-defined scripts
* [ ] `hsproject.toml` (scripts, skelly config, etc.)
* [ ] C libraries
* [ ] CPP support
* [ ] Flags + other conditional stuff
* [ ] Share hspackage config (e.g. in a monorepo)

Long shot:
* [ ] New package repository
    * Hackage for Skelly
    * New sdist manifest format (no more cabal files)
    * No docs
* [ ] New docs site
    * Generate intermediate data format with docs and type signatures
    * Generate docs from intermediate data format
        * Decouples docs generation from compiler
        * Docs for an old version of a package uses latest styling + functionality