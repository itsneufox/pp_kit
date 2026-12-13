# pp_kit

Pawn libraries for open.mp, made with [PawnPlus](https://github.com/IS4Code/PawnPlus), together in one place.

| Library | What it does | Include folder |
|---|---|---|
| [pp_hooks](https://github.com/itsneufox/pp_hooks) | Hooks for callbacks and native functions | `pp_hooks` |
| [pp_foreach](https://github.com/itsneufox/pp_foreach) | `foreach` for players, NPCs, vehicles, actors and your own lists | `pp_foreach` |
| [pp_va](https://github.com/itsneufox/pp_va) | Pass variable arguments on to other functions | `pp_va/includes` |
| [pp_language](https://github.com/itsneufox/pp_language) | Translations for your server | `pp_language/includes` |
| [pp_mysql](https://github.com/itsneufox/pp_mysql) | MySQL queries that wait for their result | `pp_mysql` |
| [pp_unique](https://github.com/itsneufox/pp_unique) | A new number on every include, for names in macros. Needed by pp_hooks | `pp_unique` |

Every library still has its own repository, with its documentation, releases and issues. You can also use just one of them. This repository only links to them.

## Download

```bash
git clone --recurse-submodules https://github.com/itsneufox/pp_kit.git
```

Don't use GitHub's "Download ZIP" button here: it leaves the library folders empty.

Then add the include folders you need to your compiler options, for example `-ipp_kit/pp_hooks -ipp_kit/pp_unique`. Each library's README lists what else it needs.

## Update

```bash
git pull
git submodule update --init
```

## License

Every library has its own license, see its folder.
