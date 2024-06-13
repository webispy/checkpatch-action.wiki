
### Example

* https://github.com/nugulinux/.github/blob/master/.github/workflows/checkpatch.yml

```yaml
name: Pull Request
on: pull_request

jobs:
  checkpatch_review:
    uses: nugulinux/.github/.github/workflows/checkpatch.yml@master
    with:
      commits: ${{ github.event.pull_request.commits }}
      head_sha: ${{ github.event.pull_request.head.sha }}
```