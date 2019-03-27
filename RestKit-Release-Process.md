RestKit Release Process

- [ ] Branch SDK from current master using release name as branch name.
  ```
  git checkout -b <release-name>
  ```
- [ ] Make changes in new branch
- [ ] Run the tests and make sure all are passing. Update tests as needed
- [ ] Assess coverage. Add new tests as needed
- [ ] Test on Linux. Update / add tests as needed
  - [ ] Make sure the allTests array contains all the tests -- this is still manual
- [ ] Update Readme
- [ ] Update CHANGELOG.md
- [ ] Update version ids throughout (bump version?)
  - [ ] README.md
  - [ ] Source/RestKit/RestRequest.swift
- [ ] Create a PR from release branch to `master` for the new release
- [ ] When tests pass and PR review is complete, merge PR to master
- [ ] Tag master commit with release id (Swift convention is to use lightweight tags) & push tag to github
   ```
   git tag <release-name>
   git push --tags
   ```
- [ ] Build the binaries for Carthage download
    ```
    Scripts/generate-binaries.sh
    ```
- [ ] Create Release in GitHub repo.
  - [ ] Copy text from Changelog into the description.
  - [ ] Attach the `RestKit.framework.zip` built above to the release.
- [ ] Publish the release.
- [ ] Create and publish coverage report

