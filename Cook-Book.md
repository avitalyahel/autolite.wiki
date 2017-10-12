# Content

This page contains example implementations of `autolite`.

1. [Job Queue](#1.-Job-Queue-(In-Design))

***

# 1. Job Queue (In Design)

A job queue is a list of tasks, executed once in the order submitted. The design with `autolite` is to have a main parent task which specify the schedule and system pool. All "jobs" shall be child-tasks inheriting schedule and conditions from the parent, executing specified command only once. Child tasks shall acquire a logical resource for locking.

### CLI

For example, creating continuous queue of jobs:

#### 1. Parent Task: 

```
autolite task create job-queue --continuous --condition "-n `autolite task read job-queue -r | grep resouece:<system>`" --command "./daily-setup"
```
* `--continuous` is set so this task would run every minute.
* `--condition` is defined by free systems, which will subsequently be inherited by the child-tasks.
* `--command` is defined to run every time there is available system, and perform daily setup (_i.e._, pull latest from git).

#### 2. for each Job: 

```
autolite task create 1st-job --inherit job-queue --command "./1st-job-exe `./choose-system`" --once
autolite task create 2nd-job --inherit job-queue --command "./2nd-job-exe `./choose-system`" --once
...
```
* `--inherit` **\[WIP\]** specifies the name of the parent task, set the parentage and copies parent's attributes.
* `--command` overrides parent's command with specific task command, including `./choose-system` on which child-task's `exe` will run. Every autolite `<exe>` receives the task's name as named arg `task=<name>`, added to args specified by user. This `<exe>` needs initally to: `autolite task <name> acquire <system>` **\[WIP\]**, so other tasks won't interrupt. Reaource shall be released on task end.
* `--once` **\[WIP\]** is set so this task would run only if it never ran before (LAST is empty).




