===========================
fttest - Unity Test Harness
===========================

This is the source code repo for the Stratus Unity test harness.

Natural Docs [documentation](https://s3.amazonaws.com/stratus-eht/fttest/docs/index.html)
is continuously built by [Jenkins](https://stratus.ci.cloudbees.com/job/fttest/)
for the `master` branch of this project.

It is run from Linux "test hosts" that are installed from the
[stratus-lab](https://github.com/stratustech/chef-stratus-lab) Chef cookbook.
Software package that this project requires (e.g. RPMs, CPAN packages, etc)
should be added there, rather than directly included in this repository.
The exception are components that we fork and modify.

Please do not add binaries to this repository - first discuss with the
[Multisite Team](mailto:multisite.team@stratus.com).

Getting Started
---------------

From a test host (e.g. {lindsay,anna,martina}.sn.stratus.com), in a test
directory (e.g. `/test_logs1/myuser/mytestdir`), do the following:

Checkout the fttest source repository:

```
> cd /sandbox/myuser
> git clone git@github.com:stratustech/fttest.git [local-repo-dir-name]
```

Make a `project` symlink in a new test directory that poings to the fttest source repository:


```
> ssh lindsay.sn.stratus.com
> cd /test_logs1/myuser/mytestdir
> ln -s /sandbox/myuser/fttest project

```

Run the `fttest` command with the `--help` switch for more information:

```
> fttest --help
```

===========================
deposit_information.json file required to backup this repo by Iron Mountain. So, deletion of this file will effect backup failure
===========================
