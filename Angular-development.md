# restarting development

## setup
* fresh checkout + `yarn install` modifies `yarn.lock` - is it normal? 

## workflows

* `yarn test packages/core/test:test` to run tests



# prvious

## ngIvy
* run tests on node with:
  * bazel: `bazel run packages/core/test/render3:render3`
  * ibazel:`./node_modules/\@bazel/ibazel/bin/darwin_amd64/ibazel run packages/core/test/render3:render3`  
* run compiler tests: 
  * `bazel run packages/compiler-cli/test/compliance`

## bazel / ibazel
* ibazel still has issues: https://github.com/bazelbuild/bazel-watcher/issues/117
* ref: https://github.com/alexeagle/angular-bazel-example/wiki/Getting-Started 

### update bazel version
* need to install new version: https://docs.bazel.build/versions/master/install-os-x.html