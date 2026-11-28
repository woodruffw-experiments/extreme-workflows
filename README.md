# extreme-workflows

The branches in this repo are designed to test various edge cases in GitHub's APIs, so that zizmor can handle them reliably.

Cases (by branch name):

- `n100` -- 100 "hello world" workflows, named `hello1.yml` through `hello100.yml`
- `n150` -- like `n100` but 150 instead
- `n200` -- like above but 200 instead
- `n500` -- like above but 500 instead
- `5mb-workflow` -- a single `big.yml` workflow that has 5MB of text in it
- `n10-5mb-workflow` -- like above but 10 big workflows, named `big1.yml` through `big10.yml`
