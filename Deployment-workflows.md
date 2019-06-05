## Best practices when deploying a new application version

### Tag and deploy a "release candidate" version to a dev environment

Example: Upgrading from `2.1.0` to `2.1.1`

1. Tag target commit (usually a branch head) of application repo with tag `2.1.1-rc1`
2. Build, push and deploy version `2.1.1-rc1` to the `dev` environment

```
# assumes bin scripts configured to use bin/deploy as ecs-utils CLI entrypoint
bin/deploy build --tag 2.1.1-rc1
bin/deploy push --tag 2.1.1-rc1
bin/deploy apply --tag 2.1.1-rc --env dev
```

3. Verify live application functionality on dev environment
4. If fixes required, commit fixes and go back to step 1, incrementing the release candidate version when tagging (e.g. `2.2.1-rc2`)
5. After application functionality is verified, merge into master (if applicable) and tag as `2.1.1`, then build/push/deploy to prod environment.

This process avoids the situation of having two images with the same tag but different application versions, so that ECS will detect the version change and replace outdated task instances running a prior image version. However, if a change must be made to the application while keeping the same image, redeployment of ECS services can be forced with the ecs-utils `redeploy` command.