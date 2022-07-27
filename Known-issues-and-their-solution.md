### Could not find any definition of libraries
**Error**

```
ERROR: Could not find any definition of libraries [github.com/Mellanox/ci-demo@master]
org.codehaus.groovy.control.MultipleCompilationErrorsException: startup failed:
WorkflowScript: Loading libraries failed
```
**Root cause**

[GitHub Groovy Libraries](https://plugins.jenkins.io/pipeline-github-lib/) plugin is missing

It's required to load the ci-demo as shared library. See comments in [this file](https://github.com/Mellanox/ci-demo/blob/2e9684f01b600287e548b17ff33cec56aa283231/.ci/Jenkinsfile.shlib#L4)

**Solution**

**Alternative 1**

Install GitHub Groovy Libraries plugin

**Alternative 2**

Define ci-demo as a pipeline library _Manage Jenkins -> Configure System -> Global Pipeline Libraries_ and change the [Jenkinsfile](https://github.com/Mellanox/ci-demo/blob/2e9684f01b600287e548b17ff33cec56aa283231/.ci/Jenkinsfile.shlib#L4) from `@Library('github.com/Mellanox/ci-demo@master')` to `@Library('ci-demo@master')`



### Scripts not permitted to use method hudson.model.Node getNumExecutors.

**Error**

```
Scripts not permitted to use method hudson.model.Node getNumExecutors. Administrators can decide whether to approve or reject this signature.
org.jenkinsci.plugins.scriptsecurity.sandbox.RejectedAccessException: Scripts not permitted to use method hudson.model.Node getNumExecutors
```

**Root Cause**

Jenkins [sandbox](https://www.jenkins.io/doc/book/managing/script-approval/) limits script execution due to security reasons


**Solution**

Go to _Manage Jenkins -> In-process Script Approval_

Approve the `hudson.model.Node getNumExecutors` script