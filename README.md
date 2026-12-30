# MovieActions

GitHub Actions renderer for CinAiMations (What If series).

- Episode source lives in private GitLab subgroup `openfiddles/cinaimations`, one repo per episode.
- This repo's workflow pulls each episode repo, compiles it, renders MP4, uploads artifact.
- Episode repos provide `render.sh` or `package.json` with a `render` script outputting `dist/*.mp4`.
- Required secret: `GITLAB_TOKEN` (GitLab token, read_repository on the CinAiMations subgroup).
- Style locks: flat 2D characters in real 3D world, simple U / |< mouths (no detailed scary mouths), Qumi inside phone when she appears, captions clear of faces, approval package before posting. Nothing auto-posts.
