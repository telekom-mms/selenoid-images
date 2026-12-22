# Copilot Project Notes

## Project purpose

This repository is a fork of `aerokube/images` (module path still `github.com/aerokube/images`). The user builds it in TeamCity, not with the GitHub Actions workflows in `.github/workflows/`.

This repository builds and distributes browser Docker images used by Selenoid and Moon. It contains both the Go-based image builder and the Dockerfiles, entrypoints, and supporting assets used to assemble browser and Selenium-related images.

## Main components

- `cmd/` defines the `images` CLI using Cobra. Browser build commands are `chrome`, `chromium`, `edge`, `firefox`, `opera`, and `yandex`; `version` reports build metadata.
- `build/` implements each browser's image build flow and shared Docker build, download, test, and push helpers.
- `static/` contains the Docker build contexts and runtime assets. Go generation embeds this tree into the builder binary using `pkger`; edits to these files are therefore included in generated builds.
- `selenium/` contains supporting images and tools, including the base image, Android, video, and external-host components. Android image creation is handled separately by `selenium/automate_android.sh`.
- `docs/` contains AsciiDoc documentation, especially `docs/building-images.adoc` for image build usage.
- `ci/` and `.github/workflows/` hold test, build, and release automation.

## Image builder flow

Each CLI browser command maps shared flags into a `build.Requirements` value and calls its browser-specific `Build` method. Most browser builds create an intermediate `selenoid/dev_*` image, then prepare and build the final image from the corresponding `static/<browser>` context. The shared `Image` helper copies embedded context files to a temporary directory, invokes Docker, can run the optional container test suite, and can push all requested tags.

The browser package source (`--browser`) can be an APT package version, a local package path, or an HTTP(S) package URL. Local/remote package files are placed in the temporary build context. Drivers and some runtime components are downloaded during builds; `latest` is supported for several version options. Firefox has legacy image logic for older versions and otherwise bundles Selenoid, geckodriver, and a generated `browsers.json`.

Common options include:

- `-t, --tag`: one or more required Docker image tags.
- `-b, --browser`: browser package version, package path, or package URL.
- `-d, --driver-version`: driver version (default `latest`, where the command uses this flag).
- `-c, --channel`: browser channel (default `default`; supported channels vary by browser).
- `-n, --no-cache`: disable Docker build cache.
- `--test`, `--tests-dir`, `--ignore-tests`: run the optional Java/Maven Selenoid container test suite; by default the test directory is expected at `../selenoid-container-tests`.
- `-p, --push`: push the resulting tagged image(s).

Chromium uses the same package-source and Docker flow but does not download a WebDriver in its builder; its tests identify the browser as Chrome. Firefox additionally accepts `--selenoid-version` (default `latest`) and `--selenium-version`.

## Development and validation

- The root module is `github.com/aerokube/images` and targets Go `1.21.4`.
- After changing embedded `static/` assets or the generator configuration, install `pkger` and run `go generate github.com/aerokube/images` before building.
- Core checks: `ci/test.sh` runs `go test -race -v -coverprofile=coverage.txt -covermode=atomic ./...`; `ci/build.sh` generates embedded assets, builds the binary, and creates cross-platform artifacts under `dist/`.
- Pull requests run tests and build via `.github/workflows/test.yml`. Pushes to `master` run `.github/workflows/build.yml`; published releases run tests/build and upload `dist/*` via `.github/workflows/release.yml`.
- Image builds require Docker. Optional image integration tests require the sibling `selenoid-container-tests` checkout plus Java and Maven.

## Useful starting points

- Build instructions and browser-specific examples: `docs/building-images.adoc`.
- Shared CLI options and command registration: `cmd/root.go`.
- Shared Docker build/test/push implementation: `build/base.go`.
- Embedded asset generation: `main.go` and `ci/build.sh`.
- Browser image contexts and runtime behavior: `static/<browser>/`.

## Known issues and findings

- `pkged.go` is gitignored, so any change in `static/` only takes effect after `go generate github.com/aerokube/images` and rebuilding the `images` binary.
- A single Dockerfile builder stage can be tested with `docker build --target go --build-arg VERSION=test static/chrome`; the `VERSION` argument is required because the final stage uses it in `FROM`.
- Devtools proxy (`static/chrome/devtools`): it finds Chrome's dynamic debugging port through `DevToolsActivePort` in Chrome's profile directory under `/tmp`. Since Chrome 158 the directory is named `org.chromium.Chromium.scoped_dir.*` (no leading dot); older versions use `.org.chromium.Chromium*` / `.com.google.Chrome*`. `detectDevtoolsHost` must match all forms; otherwise it falls back to port 9222, the CDP library reports a misleading `could not resolve IP for 127.0.0.1`, and the proxy answers the WebSocket handshake with HTTP 200 instead of 101 (Selenium: `Could not create DevTools`). Look for `[BROWSER_URL_ERROR]` in the browser container log.
- The `browser`/`page` handlers in `devtools.go` only log errors and return without an HTTP error status, which causes the HTTP 200 above.
- Devtools unit tests can run without a local Go install: `docker run --rm -v "${PWD}\static\chrome\devtools:/devtools" -w /devtools golang:1.24-trixie go test -race`.
- Local end-to-end check without the `images` CLI: copy `static/chrome` to a temp dir, add a matching Linux `chromedriver`, convert `entrypoint.sh` to LF (CRLF breaks the container on Windows), build `static/chrome/apt` as `selenoid/dev_chrome:<tag>` (`VERSION` = apt version such as `159.0.8154.112-1`), then build the temp context with `--build-arg VERSION=<tag>`. Run it with ports 4444 and 7070, create a session via `POST /session`, and send an HTTP Upgrade request to port 7070 (`/` or `/page`); expect `101`.
