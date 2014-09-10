**_WIP_**

# Making a release 

## Working on the source
* Checkout master branch
* Merge to specific/latest commit of canary
* Ensure property `version` of package files `bower.json` and `package.json` are correct (next version)
* Run `grunt build` and `grunt changelog`
* Check all files has been generated:
 * in `dist/` should exist both `angular-translate.js` and minified `angular-translate.min.js`
 * in `dist/angular-translate-{…}/` should exist several sub modules
 * the `CHANGELOG.md` should have been updated
* Make a commit of this changes calling `Release 1.2.3`
* Push it :shipit: 

## Propagate new release
### Git Tag / GitHub Release
A GitHub release is basically a git tag, but with optional description and download option.
* Either create a tag by Git (on this master `v1.2.3`)
* Or (recommended): [Create a release](https://github.com/angular-translate/angular-translate/releases) and copy/paste the latest changelog additions into it.

This ensures bower will find the new release.

## Sub modules
Each release contains several additional modules, i.e. `dist/angular-translate-handler-log/angular-translate-handler-log.(min.)js`. For each of them the corresponding repository have to be updated
* Copy the new files
* If there are changes:
 * Update the version of the package itself.
 * Check the required `angular-translate` dependency pattern: Is this correct?
 * Commit the changes
 * Create a new tag / release.

### NPM Registry
The new generated release must be published via `npm publish`. Ensure this is made with the correct version!