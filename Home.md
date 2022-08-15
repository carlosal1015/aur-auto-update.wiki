Welcome to the aur-auto-update wiki!

# 📄 `./github/workflows/update.yml`

## [GitHub Actions 的工作流程语法](https://docs.github.com/cn/actions/using-workflows/workflow-syntax-for-github-actions)

- [`on.schedule`](https://docs.github.com/cn/actions/using-workflows/workflow-syntax-for-github-actions#onschedule)
- [`on.workflow_dispatch.inputs`](https://docs.github.com/cn/actions/using-workflows/workflow-syntax-for-github-actions#onworkflow_dispatchinputs)
- [`on.push.<branches|tags|branches-ignore|tags-ignore>`](https://docs.github.com/cn/actions/using-workflows/workflow-syntax-for-github-actions#onpushbranchestagsbranches-ignoretags-ignore)
- [`jobs.<job_id>.runs-on`](https://docs.github.com/cn/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idruns-on)
- [`jobs.<job_id>.container`](https://docs.github.com/cn/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idcontainer)
- [`jobs.<job_id>.steps`](https://docs.github.com/cn/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idsteps)
- [`jobs.<job_id>.steps[*].name`](https://docs.github.com/cn/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idstepsname)
- [`jobs.<job_id>.steps[*].id`](https://docs.github.com/cn/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idstepsid)
- [`jobs.<job_id>.steps[*].run`](https://docs.github.com/cn/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idstepsrun)

```sh
time=$(date +%F-%T)
echo $time
2022-08-14-18:16:15
```

* [actions/cache](https://github.com/actions/cache)

- [`jobs.<job_id>.uses`](https://docs.github.com/cn/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_iduses)
- [`jobs.<job_id>.with`](https://docs.github.com/cn/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idwith)

* [actions/checkout](https://github.com/actions/checkout)

- [`pacman`](https://man.archlinux.org/man/pacman.8)

- [`git`](https://archlinux.org/packages/extra/x86_64/git)
- [`jq`](https://archlinux.org/packages/community/x86_64/jq)
- [`nvchecker`](https://archlinux.org/packages/community/any/nvchecker)
- [`pacman-contrib`](https://archlinux.org/packages/community/x86_64/pacman-contrib)
- [`openssh`](https://archlinux.org/packages/core/x86_64/openssh)

- [`echo`](https://man.archlinux.org/man/echo.1)
- [`install`](https://man.archlinux.org/man/install.1)
- [`cp`](https://man.archlinux.org/man/cp.1)
- [`useradd`](https://man.archlinux.org/man/useradd.8)
- [`git-config`](https://man.archlinux.org/man/git-config.1)
- [`mkdir`](https://man.archlinux.org/man/mkdir.1)
- [`sed`](https://man.archlinux.org/man/sed.1)
- [`nvchecker`](https://man.archlinux.org/man/nvchecker.1)
- [`grep`](https://man.archlinux.org/man/grep.1)

# 📄 `ssh_config`

- [`ssh_config`](https://man.archlinux.org/man/ssh_config.5.en)

# 📁 `update-scripts/`