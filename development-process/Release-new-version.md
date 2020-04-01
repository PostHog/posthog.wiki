To release a new version:

1. Write up a changelog of all the changes made between the current version and the new version. You can run 
`git log --merges --grep 'Merge pull request' --pretty=format:%s [old-version]..head`
 to get every PR made between the previuous version and now
2. Update `VERSION` in `posthog/settings.py` AND `posthog-production/settings.py`
3. `git tag -a [version] -m "Version [version]"`
4. `git push origin head --tags`

Once a new docker image has been built for the new version, open the [charts](https://github.com/PostHog/charts) repo and make the changes:

1. Edit the two versions in [Chart.yaml](https://github.com/PostHog/charts/blob/master/posthog/Chart.yaml)
2. Change the docker tag in [values.yaml](https://github.com/PostHog/charts/blob/master/posthog/values.yaml#L6)
3. `git commit -m 'Bump PostHog app version to 1.0.XX, release chart version 1.0.YY'`
4. `git tag -a 1.0.YY -m "Version 1.0.YY"`
5. `git push && git push origin head --tags`
