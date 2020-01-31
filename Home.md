## Welcome to the WKND wiki!

The `aem-guides-wknd` repository is used to store code for the [tutorial](https://docs.adobe.com/content/help/en/experience-manager-learn/getting-started-wknd-tutorial-develop/overview.html) and the [reference site](https://wknd.site/content/wknd/us/en.html). 



## Branching Strategy

Below is the branching strategy for `aem-guides-wknd` and the intended use case.

| Branch Name | Description | Use Case |
|-------------|-------------|----------|
| `master`    | The latest stable version of the codebase | Standard branch to deploy the full reference site. |
| `develop`   | The latest code that has not yet been released. | If you want to test the "bleeding edge" version of the reference site. All PRs for new features and bugfixes will go through this branch first. |
| `demo`      | The same codebase as `master` but with all content filters set to overwrite. | If you want to "reset" an environment to a pristine state and overwrite any changes made locally. This will be the most reliable branch for repeatable deployments. |
