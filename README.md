<p align="center">
  <img src="docs/assets/guide-capture-logo.svg" alt="guide-capture logo" width="160" height="160">
</p>

<h1 align="center">guide-capture</h1>

<p align="center">
  <strong>Clean, anonymised Android screenshots for guides</strong>
</p>

<p align="center">
  <a href="https://github.com/edbfi/guide-capture/actions/workflows/ci.yml?query=branch%3Amain"><img src="https://img.shields.io/github/actions/workflow/status/edbfi/guide-capture/ci.yml?branch=main&amp;event=push&amp;label=CI&amp;style=flat" alt="CI"></a>
  <a href="https://git.savannah.gnu.org/cgit/bash.git/" title="GNU Bash source"><img src="https://img.shields.io/badge/Bash-4EAA25?style=flat&amp;logo=gnubash&amp;logoColor=white" alt="Bash"></a>
  <a href="https://github.com/python/cpython" title="CPython source"><img src="https://img.shields.io/badge/Python-3776AB?style=flat&amp;logo=python&amp;logoColor=white" alt="Python"></a>
  <a href="https://android.googlesource.com/platform/external/qemu" title="Android Emulator source"><img src="https://img.shields.io/badge/Android_Emulator-3DDC84?style=flat&amp;logo=android&amp;logoColor=white" alt="Android Emulator"></a>
  <br>
  <a href="https://github.com/edbfi/guide-capture/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0--or--later-blue?style=flat" alt="License: AGPL-3.0-or-later"></a>
</p>

Takes screenshots of an app in a disposable Android emulator, covers the personal data you mark and numbers the steps. You get one PNG per step, ready for review.

<p align="center">
  <img src="docs/assets/preview.png" alt="Two finished screenshots of a made-up Danish club app. In step 1, Messages is outlined and the user's name is covered. In step 2, New message is outlined and every sender and message is covered." width="560">
</p>

## Quick start

You need a Mac with Apple Silicon.

1. Get guide-capture. Then add the [tools](docs/setup.md#tools) and a [sealed phone](docs/setup.md#sealed-phone), the encrypted Android image that every run starts from.

   ```sh
   git clone https://github.com/edbfi/guide-capture
   cd guide-capture
   bin/guide-capture doctor
   ```

2. When `doctor` passes, start the phone and open your app or page.

   ```sh
   bin/guide-capture boot android
   bin/guide-capture open android https://example.dk
   ```

3. Take a screenshot of each step, then tap on to the next.

   ```sh
   bin/guide-capture shot android 01
   bin/guide-capture tap android '{"text":"Beskeder"}'
   bin/guide-capture wait android '{"text":"Ny besked"}'
   bin/guide-capture shot android 02
   ```

4. Look through the screenshots in `private/runtime/raw-captures/`. List what to cover and highlight in `specs/my-guide.json`, as shown in [Guide file](docs/setup.md#guide-file).

5. Make the finished images and shut the phone down.

   ```sh
   bin/guide-capture annotate specs/my-guide.json
   bin/guide-capture kill android
   ```

The images are in `private/reviewed-output/`, in a folder named after the guide. See [a finished guide](examples/hvordan-bruger-jeg-os2faktor/). If `annotate` failed or a cover is wrong, [run it again](docs/setup.md#corrections) without a new capture.

## Protecting personal data

> [!WARNING]
> guide-capture does not find personal data for you. It covers only what you mark. Check every finished image at full size before you share it.

- **Solid covers.** Marked areas are painted over completely, never blurred.
- **Nothing is published.** Copy only approved images out of `private/`. Git ignores that folder, and it holds uncovered screenshots and logs.
- **Every run is disposable.** `kill android` deletes the decrypted phone. Always run it, even after an error. Uncovered screenshots and logs stay until you delete them.
- **No secrets in commands.** Type passwords and codes directly in the emulator. The only exceptions are the two [protected sign-ins](docs/setup.md#protected-sign-ins).

Use the [review checklist](skills/guide-capture/references/annotation-redaction.md) before you approve images. Agents must follow the [capture procedure](skills/guide-capture/SKILL.md).

[Setup and operation](docs/setup.md) also covers corrections, more commands and development.

## License

© edbpede. [AGPL-3.0-or-later](LICENSE). Third-party components and tools keep their own licenses and notices.
