# Archives

Opens zip, 7z and rar archives on Android and extracts all of one or just the parts you pick. It also makes zip and 7z archives, with an optional AES-256 password. The engine is the Rust archive tool from FerroOS.

## Privacy

Archives asks for no permissions at all, so it can't reach the internet. It sees only the archives you open and the folders you add, and writes only where you tell it. It keeps no logs, no history of what you opened and no passwords, and nothing goes to cloud backups. A switch hides it from screenshots and recent apps.

## Safe extracting

Nothing in an archive can write outside the folder you chose or replace a file that's already there. Symbolic links are skipped, zip bombs are stopped, and a file only gets its real name once it's fully written.

## Using it

- **Open an archive** from the app, or with "Open with" in another app, then choose **Extract here** or **Extract to…**
- **Add a folder**, select files, and choose **Make an archive**

Split archives and adding to an existing archive aren't supported yet.

## Download and build

Every push to `main` that passes the tests publishes signed APKs: `archives-android-arm64.apk` for phones, `archives-android-x86_64.apk` for the emulator. The certificate's SHA-256 is in `android/release-cert.sha256`.

```sh
cargo test --manifest-path core/Cargo.toml
android/build-android.sh arm64-v8a release
```

## License

MIT or Apache-2.0, at your option.
