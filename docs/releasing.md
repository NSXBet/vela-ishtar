# Release a version

The version comes from `Info.plist`, and the list of changes in the app comes from `CHANGELOG.md`. Edit those two files, and not what is generated from them.

1. Change `CFBundleShortVersionString` and `CFBundleVersion` in `Info.plist`.
2. Add a `## [x.y.z]` section at the top of `CHANGELOG.md`. The first line of text after the header goes to the version dot, up to the end of that line.
3. Run `make test`.
4. Run `make release`. It writes the version and the number of tests in the README, builds the app, and makes `build/VelaIshtar-x.y.z.zip`. It prints the SHA256.
5. Check the signature:

   ```sh
   codesign -dvv "build/Vela Ishtar.app"
   ```

   `Authority=Vela Ishtar Code Signing` is right. `Signature=adhoc` means that this Mac does not have the [signing certificate](keychain-signing.md), and each person has to allow the Keychain again after the update.
6. Commit, create the tag `vx.y.z`, and push both.
7. Create the GitHub release with the zip. `make release` prints the command.
8. Change the version and the SHA256 of the cask in [NSXBet/homebrew-tap](https://github.com/NSXBet/homebrew-tap).
9. Download the zip from the release, and check that its SHA256 is the one in the cask.

The bell of the installed apps finds the new version at the next check, at most once in six hours. Drafts and prereleases do not count.

To draw the pictures of the pill again, use the command at the top of [`Tools/snapshot_main.swift`](../Tools/snapshot_main.swift). It writes them in `docs/assets/`, and pictures of the popover in `/tmp/vela-snapshots/`.
