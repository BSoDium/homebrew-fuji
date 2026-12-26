# homebrew-fuji

Homebrew casks for [Fuji Import and Fuji Keep](https://github.com/BSoDium/Fuji-import).

```sh
brew install --cask bsodium/fuji/fuji-import bsodium/fuji/fuji-keep
fuji-import-setup
```

Homebrew 6 and later ask you to trust a third-party tap before it loads it. Naming the cask in full, as above, trusts just
those two casks. Or trust the whole tap: `brew tap bsodium/fuji && brew trust bsodium/fuji`.

Fuji Import and Fuji Keep are free and not signed by Apple (that needs a paid developer account), so macOS would
block Fuji Keep the first time. The Fuji Keep cask removes the "downloaded from the internet" flag from the app
after installing it, and runs no other command. Homebrew's own cask repository no longer takes casks that fail
Gatekeeper, which is why this is a separate tap. Read `Casks/fuji-keep.rb` before you trust it: it is short.

## Notes

- Homebrew itself: https://brew.sh
- Intel Macs install only `fuji-import`: Fuji Keep needs Apple silicon.
- If you already put Fuji Keep in `/Applications` by hand, delete it first, or add `--force` to the install.
- To remove Fuji Import, run `fuji-import-remove` BEFORE `brew uninstall --cask fuji-import`: Homebrew alone
  leaves the installed app and its background check. Your photos and settings backup are never touched.

Versions and checksums update themselves from the project's releases (`.github/workflows/bump.yml`).
