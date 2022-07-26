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

Install GitHub Groovy Libraries plugin