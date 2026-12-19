# About this fork

This repository is Storyteller with the changes listed below. Storyteller lives on GitLab at <https://gitlab.com/storyteller-platform/storyteller>. Report problems with Storyteller itself there.

The `patched` branch is an upstream server release with these changes on top. The image workflow checks the newest upstream v3 release hourly, on pushes to `patched` and on manual runs. It builds only missing images for that release and the last commit that affects the server. It first rebases that commit onto the release and runs the test suites upstream's CI runs, except the mobile app's, and the tests these changes add. Images are built and published only if they all pass. The workflow updates the image tags even when all images already exist.

It builds every image upstream publishes, the same way: the CPU image for amd64 and arm64, and the GPU variants for amd64 (CUDA 13.1.0, 12.9.0 and 11.8.0, and Vulkan). The images carry upstream's tag names, so `registry.gitlab.com/storyteller-platform/storyteller:web-v3.0.0-beta.69-cuda-12.9.0` becomes `ghcr.io/pixelhabits/storyteller:web-v3.0.0-beta.69-cuda-12.9.0`. `patched` always names the newest CPU image, and `patched-<variant>` the newest of each GPU variant.

## Changes

- 2026-12-19, `fix(ghost-story): keep decoded audio on the source's timeline`. FFmpeg skips audio packets it cannot decode, such as many packets in xHE-AAC audiobooks, so every sentence the aligner found was placed too early.
- 2026-12-19, `feat(web): write the book's uuid into its EPUB files`. The ebook and readaloud files carry `<meta property="storyteller:book-uuid">`, so a reader that has only the file can ask the server for its place in the book.
- 2026-12-19, `fix(clients): check server progress before resuming playback`. Remote controls and CarPlay wait up to one second for a newer server position. Play in the app does this only with **Auto-navigate to server position** on. A second tap on Play/Pause cancels the start. If you move while waiting, playback starts where you moved. Resuming after an interruption skips the check.
- 2026-12-19, `fix(apple): use AVPlayer for standalone audiobooks`. On iOS 18, AVAudioPlayer cannot open some xHE-AAC books that AVPlayer plays.

The fork also adds two files of its own: this file and the image workflow, both on 2026-12-19.

## Licences

The changed decode code is in `libraries/ghost-story`, which is under the GNU General Public License version 3 (`libraries/ghost-story/LICENSE.md`). The rest of Storyteller is under the MIT License (`LICENSE`). This fork keeps both licence files as upstream has them. Each change is under the licence of the component it changes.
