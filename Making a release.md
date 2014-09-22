**_WIP_**

# Making a release 

The following steps describe the release flow for _angular-translate_, including the source and also the website and online docs. It's required that your local structure for all angular-translate modules and extensions look something like this (you might have a `angular-translate-project` folder for that):

```sh
- angular-translate
- bower-angular-translate
- bower-angular-translate-handler-log
- bower-angular-translate-interpolation-messageformat
- bower-angular-translate-loader-partial
- bower-angular-translate-loader-static-files
- bower-angular-translate-loader-url
- bower-angular-translate-storage-cookie
- bower-angular-translate-storage-local
- docs
```

The actual angular-translate project sits right next to all it's bower packages as well as the `docs` repository.

### Release steps

- Make sure to get the latest and greatest from `canary` branch (`git pull <origin> canary`)
- Checkout `master` branch (`git checkout master`)
- Merge latest and greatest from `canary` (`git merge canary`)
- Check version number of `package.json` and `bower.json` (version/release depends on incoming changes)
- Run `grunt build` (This will create packages for `bower` repositories)
- Run `grunt changelog:<last-tag>` (this will update `CHANGELOG.md` accordingly)
- If everything looks fine, add existing changes and make a release commit (`git add . ; git commit -m "chore(*): release <version number>`)
- Create a tag (`git tag <version number>`)
- Push the releases incl. tags (`git push <origin> master --tags`)
- Update bower packages with the following steps (for each package):
  - `cp -rf dist/angular-translate*.js ../bower-angular-translate/`
  - `cp -rf dist/angular-translate-handler-log/angular-translate-handler-log*js ../bower-angular-translate-handler-log/`
  - etc.
  - Update bower packages with new releases (that for each package):
    - `cd bower-angular-translate-[package]`
    - updates `bower.json` (both version and dependencies)
    - `git add .`
    - `git commit`
    - `git tag <version number>`
    - `git push --tags <origin> master
- Optionally: in `canary`, update the version in `package.json` and `bower.json` to the next candidate (mostly next minor)
### Updating the website

- Go into angular-translate project `cd path/to/angular-translate`
- Run site generation script `./generate_site.sh` (creates a `site` folder with website)
- Remove everything what's inside `docs/` repository
- Copy `site` contents to `docs` (`cp -rf site/* ../docs/`)
- Copy everything what's inside `docs/docs/en/*` to root (`cp -rf docs/en/* .`)
- Copy each language to root level (`cp -rf docs/en .`, `cp -rf docs/fr .` ...)
- Force add everything (`git add -A`)
- Commit changes (`git commit -m "updates docs"`)
- Force push changes (`git push -f <origin> gh-pages`)

**BOOM that's it**


### NPM Registry
The new generated release must be published via `npm publish`. Ensure this is made with the correct version!