# About this fork

This repository is Storyteller with the changes listed below. Storyteller lives on GitLab at <https://gitlab.com/storyteller-platform/storyteller>. Report problems with Storyteller itself there.

The `patched` branch is an upstream server release with these changes on top. The workflow in `.github/workflows/image.yml` builds the server image and publishes it as `ghcr.io/pixelhabits/storyteller:patched`. Each hour it checks for a newer upstream release, rebases the branch onto it inside the build, runs the tests that cover the changes, and publishes a new image if they pass.

## Changes

- 2026-12-19, `fix(ghost-story): keep decoded audio on the source's timeline`. FFmpeg skips audio packets it cannot decode, such as many packets in xHE-AAC audiobooks, so every sentence the aligner found was placed too early.

The fork also adds two files of its own: this file and the image workflow, both on 2026-12-19.

## Licences

The changed decode code is in `libraries/ghost-story`, which is under the GNU General Public License version 3 (`libraries/ghost-story/LICENSE.md`). The rest of Storyteller is under the MIT License (`LICENSE`). This fork keeps both licence files as upstream has them. Each change is under the licence of the component it changes.
