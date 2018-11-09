![](images/architecture.ci-cd-pipeline.png)

* Main source code repository is hosted at [GitHub](https://github.com/TeamKDA)
* Whenever any change is pushed into GitHub, [Azure DevOps](https://teamkda.visualstudio.com) picks up the change and triggers the CI/CD pipeline
* Once Azure DevOps completes its CI pipeline, it triggers the CD pipeline that deploys changes into the `DEV` environment
* Once Azure DevOps completes deployment to `DEV`, it triggers `PROD` deployment automatically
