# Content

This page contains example implementations of `autolite`.

1. [Job Queue](#1.-Job-Queue-(In-Design))

***

# 1. Job Queue (In Design)

A job queue is a list of tasks, executed once and in the order submitted. The design with `autolite` is to have a main parent task which specify the schedule and system pool. All "jobs" shall be child-tasks inheriting schedule and conditions from the parent, executing specified command only once.

### CLI

For example, creating continuous queue of jobs:

#### 1. Parent Task: 

```
autolite task create job-queue --continuous --condition "-n `./get-free-systems`" --command "./daily-setup"
```
* `--continuous` is set so this task would run every minute.
* `--condition` is defined by free systems, which will subsequently be inherited by the child-tasks.
* `--command` is defined to run every time there is available system, and perform daily setup (_i.e._, pull latest from git).

#### 2. for each Job: 

```
autolite task create 1st-job --inherit job-queue --command "./select-system && ./1st-job-exe" --once
autolite task create 2nd-job --inherit job-queue --command "./select-system && ./2nd-job-exe" --once
...
```
* `--inherit` **\[WIP\]** specifies the name of the parent task, set the parentage and copies parent's attributes.
* `--command` overrides parent's command with specific task command, including `./select-system` on which child-task's `exe` will run.
* `--once` **\[WIP\]** is set so this task would run only if it never ran before (LAST is empty).



