# Changelog

Release notes live on GitHub:
https://github.com/anbuzin/anyspan/releases

## Releasing

1. Check that the default branch points to the intended commit and that CI
   passed. Confirm that the release tag does not exist yet. Then draft the
   release:

   ```bash
   gh release create vX.Y.Z --generate-notes --draft
   ```

2. Review the draft on GitHub and add any migration notes.
3. Publish the release. This starts `.github/workflows/publish.yml`, which checks
   and then uploads the package to PyPI. A failed check prevents upload. Do not
   reuse a published version, including `0.0.1`.

The tag supplies the package version. No version or changelog file needs an edit
for a release. A tag push or a saved draft does not start the workflow.

GitHub Free cannot configure environments in private repositories.
Before the first release, create the GitHub environment `pypi` and allow release
tags. Then add a PyPI trusted publisher for owner `anbuzin`, repository `anyspan`,
workflow `publish.yml`, and environment `pypi`. The workflow uses GitHub's
identity token. It does not need a stored PyPI token.
