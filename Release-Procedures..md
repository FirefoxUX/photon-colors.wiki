# How to generate a new release:

* Bump the version in package.json.
* Re-generate the files. `npm run build`
* `git commit -a -m "Bump the version and release."`
* `git tag vX.Y.Z`
* `git push && git push --tags`
* (Maybe `npm login`) `npm publish`
* Go to github, and draft a new release…