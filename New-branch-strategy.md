Currently, we are using github flow branch strategy (see [github flow strategy](https://www.gitkraken.com/learn/git/best-practices/git-branch-strategy#:~:text=The%20GitHub%20flow%20branching%20strategy,contains%20your%20production%2Dready%20code.) ), where all the features are merged into master branch.
According to some articles, this flow is perfect when we need to continous delivery web apps (or other projects where is not necessary to have multiple version living at the same time)
But one of the concerns is, if you merged some untested code into master this code can lead to some issues or errors to the end users

A good way to avoid this is to base our branch strategy from GitFlow branch strategy (see [Giflow branch strategy](https://nvie.com/posts/a-successful-git-branching-model/))
In this strategy, exists 2 long-living branches (master and develop), where all the feature branches (or ticket branches in our case) came from develop (we will not merge nothing into master except develop branch)
This will help us to avoid merge issues into production code (master branch)

With this strategy, we can use some tools like [git-flow](https://github.com/nvie/gitflow) (installation link [here](https://github.com/nvie/gitflow/wiki/Installation)), this tool help us to make the `release` [a bit easier](https://jeffkreeftmeijer.com/git-flow/) (you can compare the commands of `git-flow` against normal `git` sentences [here](https://gist.github.com/JamesMGreene/cdd0ac49f90c987e45ac))

> **Note**: We propose to use the git-flow only to use the `release` function, the `feature` branches will not be used due to the actual process for jira tickets and the pull request process.

## Testing
Another important proposed change is to run the acceptance tests for `develop` branch during the night (right now, the testing suite last over 5 hours to finish). We can use an [scheduled event](https://docs.github.com/es/actions/learn-github-actions/events-that-trigger-workflows) in the workflow definition of the project to run this tests. Also we can add an slack integration to notify when the tests finished into slack channel with a automated message using the same github action (see [github slack action](https://github.com/rtCamp/action-slack-notify))

## Automated Release
Other proposal is create a new workflow using github `workflow_dispatch` to [manually trigger](https://docs.github.com/en/actions/learn-github-actions/events-that-trigger-workflows#workflow_dispatch) the release. Using this way, we can define a new manual workflow to request variables like `version` in the github workflow UI like in this [example](https://riggaroo.dev/using-github-actions-to-automate-our-release-process/).
Inside this workflow we can define git commands to perform the release and prerelease and notify to slack when the release is done using the slack integration that we mentioned above.