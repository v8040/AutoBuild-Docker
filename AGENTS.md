# AGENTS.md

## Repo purpose
Docker image building repo. Each subdirectory (`derper`, `jupyterhub`, `jupyterlab`, `sharelatex`, `bentopdf`) holds a `Dockerfile`; compose files are examples only. `derper` is a standalone binary image. `images.txt` also lists external images (smartdns, sing-box, home-assistant) for mirroring only. Images are built via a manual GitHub Actions workflow and pushed to Docker Hub + GHCR

## Build and CI

- **All builds are manual** — triggered via `workflow_dispatch` in `.github/workflows/build.yml`. There are no push or PR triggers
- Only the repo owner can trigger builds (enforced by owner-only guard in the workflow)
- Build workflow selects a single project or `all` from the dropdown (bentopdf, derper, jupyterhub, jupyterlab, sharelatex, all). Default is `all`
## Local actions

- `init-runner` — sets runner timezone and NTP
- `build-plan` — resolves selected projects and outputs the build matrix
- `fetch-resources` — downloads project-specific build resources for `jupyterlab` and `sharelatex`
- `resolve-auth` — resolves the Docker auth file path and exposes it as `auth_file`
- `resolve-images` — loads, normalizes, deduplicates and resolves the mirror image list
- `sync-images` — copies images to the target registry with `skopeo`

## Platform support

- `sharelatex` is **linux/amd64 only** (TeX Live `scheme-full` doesn't install cleanly on arm64)
- All other images build for `linux/amd64,linux/arm64`

## Build-time dependencies (not in repo)

The following are fetched at build time and are **not** committed:

- **jupyterlab**: Clones oh-my-bash, oh-my-zsh, zsh-syntax-highlighting, zsh-autosuggestions; downloads a jovyantarball from a secret URL (`URL_JOVYAN`). COPY instructions in the Dockerfile reference `opt/` and `jovyan/` directories created by the `fetch-resources` action
- **sharelatex**: Downloads a fonts tarball from a secret URL (`URL_FONTS`). COPY references `custom/` directory created by the `fetch-resources` action
- **derper**: No external dependencies
- **bentopdf**: All downloads happen inside the Dockerfile (no workflow fetch step, no secrets): npm packages mirrored from the versions extracted out of the official `ghcr.io/alam00000/bentopdf-simple` image, tesseract traineddata for all languages from `tesseract-ocr/tessdata_fast` (bundled under `/wasm/tessdata/<lang>/<lang>.traineddata.gz`), Noto fonts from rawcdn.githack.com, and @fontsource/open-sans. Derived image rewrites all CDN references to same-origin paths under `/wasm/`, switches tesseract.js to a direct same-origin worker (`workerBlobURL:!1`, required because a blob worker cannot resolve root-relative URLs), and injects Noto CJK fonts into the embedded LibreOffice wasm data blob (`soffice.data.gz` + metadata in `soffice.js`) for CJK Word-to-PDF rendering; embedded docs site (`docs/`) is inert content exempt from the residual-external-reference assertions

## Image registries

Images are pushed to both Docker Hub (`docker.io/v8040/<project>`) and GHCR (`ghcr.io/v8040/<project>`)

## Code conventions

- Use `jq` for JSON manipulation — never `sed`/`grep` for structured data
- The GitHub Actions runner has `jq`, `curl` pre-installed

## Mirroring (sync.yml)

`images.txt` lists all images to sync to Tencent Cloud TCR (`ccr.ccs.tencentyun.com`). Each line is `<source_image> [target_name]` (target_name is optional; if omitted, the image name is used). Lines starting with `#` are ignored. The sync workflow uses `skopeo copy` and prefers the GHCR mirror when available.

The workflow resolves Docker auth credentials from `$DOCKER_CONFIG` or `~/.docker/config.json` in the `Resolve Docker auth` action and passes the path downstream through the `auth_file` output. Image deduplication is based on target image name. `Resolve image list` outputs input lines, duplicates skipped, GHCR redirects, and final image count. `Sync images` outputs total, synced, failed counts, and duration.

## Workflow cleanup

Both workflows delete old workflow runs, keeping only the last 2 days of history

## Secrets required

**Build**: `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `URL_JOVYAN`, `URL_FONTS`
**Sync**: `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `TCR_USERNAME`, `TCR_TOKEN`, `TCR_NAMESPACE`, `IMAGE_LIST_URL`

## Repository conventions

- Keep `.gitignore` comment-free and whitelist-based: exact rules for fixed files, path patterns for grouped sources, and only repository runtime or build directories excluded at the end, with unlisted paths ignored by the leading `*` rule
- Keep root documentation to `README.md` for users in Chinese and `AGENTS.md` for agent and contributor rules in English; put extended reference in `docs/` only when needed, state each fact once and link instead of duplicating
- Run `tb code format`, `tb code style --fix` and `tb code lint` on changed files, then run the repository gates before committing
- Write commits in English Conventional Commits as `type(scope): subject` with optional scope, use `init: subject` for the initial commit, and keep every commit to one line with no body
- Never force push or rewrite remote history; local history rewrites require explicit user approval
