# Setup and operation

Run every command from the repository folder. `bin/guide-capture --help` lists them all.

## Tools

Install these on a Mac with Apple Silicon and Homebrew in `/opt/homebrew`:

```sh
brew install age zstd imagemagick node python3
brew install --cask temurin android-commandlinetools
sdkmanager "platforms;android-36" "system-images;android-36;google_apis_playstore;arm64-v8a"
```

Then put in the emulator and platform tools named in [`android-phone.json`](../profiles/android-phone.json). `doctor` refuses the newer ones from `sdkmanager`, so these commands replace them:

```sh
(
  cd /opt/homebrew/share/android-commandlinetools || exit
  curl -fO https://dl.google.com/android/repository/emulator-darwin_aarch64-15507667.zip &&
    curl -fO https://dl.google.com/android/repository/platform-tools_r37.0.0-darwin.zip &&
    rm -rf emulator platform-tools &&
    unzip -q emulator-darwin_aarch64-15507667.zip &&
    unzip -q platform-tools_r37.0.0-darwin.zip &&
    rm emulator-darwin_aarch64-15507667.zip platform-tools_r37.0.0-darwin.zip
)
```

Run `bin/guide-capture doctor` to see what is missing. It also needs `/usr/bin/jq`, which comes with recent macOS versions.

## Sealed phone

Ask the owner of this setup for the encrypted image and its passphrase. It is not in Git, because it holds an enrolled phone. Save it as:

```text
private/runtime/sealed-goldens/android-phone.tar.zst.age
```

`boot` asks for the passphrase. Enter it only there, never in a chat.

The phone is in Danish and has Chrome and OS2faktor. It must match [`android-phone.json`](../profiles/android-phone.json), or `boot` stops.

To capture another app, or if you can't get the image, seal your own phone:

1. Set up an Android virtual device named `edb-phone-setup` in `private/runtime/avd/`. Install your app, Chrome and OS2faktor.
2. Clear cookies and site data, then shut it down.
3. Make the profile match it, and move any older sealed image away.
4. Run `bin/guide-capture seal android` and choose a passphrase. This also records the checksum in the profile.
5. When `boot` works with the sealed image, delete `edb-phone-setup.avd` and `edb-phone-setup.ini` from `private/runtime/avd/`. They are an unencrypted copy of the phone.

## Guide file

Create one JSON file per guide in `specs/`:

```json
{
  "schema_version": 1,
  "slug": "my-guide",
  "start": { "type": "url", "value": "https://example.dk" },
  "steps": [
    {
      "id": "01",
      "annotate": { "type": "highlight", "bounds": [36, 881, 1044, 1288], "number": 1 },
      "redact": [
        { "bounds": [40, 420, 620, 500], "reason": "user name" }
      ]
    },
    { "id": "02", "redact": [] }
  ]
}
```

| Field | Holds |
| --- | --- |
| `slug` | the name of the output folder: lowercase letters, digits and hyphens |
| `start` | where the guide begins: a `url` with HTTPS, or the `package` name of an app |
| `id` | the name you gave the screenshot with `shot` |
| `redact` | the areas to cover, each with a reason; required, so write `[]` if there are none |
| `annotate` | optional: the area to outline and a number from 1 to 99; add `"arrow_from": [x, y]` for an arrow |

Areas are pixels in the screenshot: left, top, right, bottom.

A step can also have `find`, what to tap, and `expect_after`, what should then appear. Write both as in [Taps and text](#taps-and-text), such as `{"text":"Filer"}`. They only guide whoever captures: no command carries them out.

Check the file with `bin/guide-capture validate specs/my-guide.json`. This needs no phone.

## Taps and text

Name what to tap by its exact `text`, `content_desc` or `resource_id`. If nothing or more than one thing matches, nothing is tapped.

| Command | Use it to |
| --- | --- |
| `wait android '{"text":"Filer"}'` | wait up to 30 seconds until something appears |
| `dump android` | save the names of everything on screen, to find what to tap |
| `web-tap android 'Lokalt login'` | tap on an Aula, UniLogin or Ishøj sign-in page when `tap` can't see it |
| `type-public android '{"resource_id":"…"}' <word>` | type a harmless search word, or its start, into an empty field; no spaces, æ, ø or å |
| `back android` | close a pop-up or the keyboard |

## Corrections

Existing images are never overwritten. To change a cover or a highlight, no new capture is needed:

1. If the guide has a folder in `private/reviewed-output/`, move it to somewhere under `private/runtime/`.
2. Correct the guide file.
3. Run `annotate` again with the run's name, which is its folder name in `private/runtime/raw-captures/`:

   ```sh
   bin/guide-capture annotate specs/my-guide.json <run-name>
   ```

Then check every image again. `annotation-report.json`, beside the images, lists their checksums and number of covers.

If the clock or icons in the status bar differ too much between steps, [capture the whole guide again](status-bar-fallback.md).

## Protected sign-ins

Only Ishøj sign-in and OS2faktor need this. Put the values in a file that only you can read:

```sh
mkdir -p private
cp .env.example private/.env
chmod 600 private/.env
```

Edit `private/.env`, then use `login-ishoj android` or `unlock-os2faktor android` on the matching screen. They type the values without printing or logging them.

> [!WARNING]
> Use these values only as [authorised for the Ishøj sign-in](login-flow-ishoj.md). Never commit the file.

## Private files

Everything sensitive is in `private/`. To keep it outside the repository, set `GUIDE_CAPTURE_PRIVATE` to another folder's full path.

## Development

You also need [uv](https://docs.astral.sh/uv/), [prek](https://prek.j178.dev) 0.5.0 or later, and ShellCheck. Install the Git hooks once, then run the checks:

```sh
prek install
scripts/smoke.sh
prek run --all-files --hook-stage manual
```
