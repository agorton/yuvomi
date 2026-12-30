# Yuvomi with the Mealie plan import

This branch builds [Yuvomi](https://github.com/ulsklyc/yuvomi) releases with one addition: importing
the shown week from a Mealie meal plan ([upstream issue #1411](https://github.com/ulsklyc/yuvomi/issues/1411)).
It is an unofficial build. The code is developed on `feat/mealie-plan-import`.

- `patches/` holds the change, without the test registration and the API fingerprint, which move with every release.
- The workflow looks for a new release each day, applies the patch, runs the suites it touches and
  publishes `ghcr.io/agorton/yuvomi-mealie:<version>-mealie` (linux/amd64).
- If the patch no longer applies or a test fails, nothing is published and an issue is opened.

Once upstream ships the feature, delete this branch and go back to the official image.
