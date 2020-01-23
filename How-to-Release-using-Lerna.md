To release a new version of Design System, first make sure that everything is committed on `development` and that all tests are passing. Run an `npm run install-all` if you have pulled in a lot of new changes.

Remove the `prerelease` tag and bump the versions in the changelog only. **Do not** bump the versions in `package.json`.  Commit this.  

Then, run `lerna publish` from the root directory.  It should ask you to bump any projects that have had changes made.  This includes any projects that have had their `package-lock.json` change.  The Design System team will work to make sure there is less `package-lock.json` churn, but for now, bump everything that Lerna tells you to.  Currently we do not have formal release versioning, so patch bumps are generally appropriate.    

If you run into a permissions error on `react-components/node_modules/@nypl/design-system-icons` folder, just delete this folder.  (it should be empty.  If it's not empty, report the bug, that's not supposed to happen

This should bump and publish all your changes!  

## Troubleshooting
If Lerna's saying you have already published your packages, run `lerna publish from-package` and go from there.

If `publish` fails on `mocha`, make sure you have mocha globally installed with `npm install -g mocha`.