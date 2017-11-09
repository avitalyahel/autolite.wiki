# Content

This page contains example implementations of `autolite`.

1. [Daily Regression](#1.-Daily-Regression-(In-Design))
2. [Job Queue](#2.-Job-Queue-(In-Design))

_________________________________________________________

# 1. Daily Regression (In Design)

In daily regression we have a set of tests running regularly every day. As an automation driver, **autolite** is ignorant to what the test coverage is; it merely manages the triggering of the test runs and their resources. Assuming the entire system list serve as pool, the system names shall be used as the acquired resources. A Parent Task is defined for all Daily tasks, providing master enabler and, each daily job is a child task.

## CLI

### 1. Parent Task
```
autolite task create Daily-Regression --daily \
    --condition '-n "autolite task read Daily-Regression --recursive --not-holding `autolite system list -1 | xargs`"' \
    --command "./daily-setup"
```
* `--daily ` is set so this task would run every midnight.
* `--condition` is set to non-acquired systems, which will subsequently be inherited by the child-tasks.
* `--command` is defined to perform initial setup (_e.g._, get latest build).

### 2. Child Tasks
```
autolite task create 1st-daily --inherit Daily-Regression --command "./1st-daily-exe"
autolite task create 2nd-daily --inherit Daily-Regression --command "./2nd-daily-exe"
```
* `--inherit` **\[WIP\]** specifies the name of the parent task, set the parentage and copies parent's attributes.
* `--command` overrides parent's command with specific task command. Every autolite `<exe>` receives the task's name as env var AUTOLITE_TASK_NAME. This `<exe>` needs initally to: `autolite task set <name> resource <system>` **\[WIP\]**, so other tasks won't interrupt. Resource shall be released at end of run.

_________________________________________________________

# 2. Job Queue (In Design)

A job queue is a list of tasks, executed once in the order submitted. The design with **autolite** is to have a main parent task which specify the schedule and system pool. All "jobs" shall be child-tasks inheriting schedule and conditions from the parent, executing specified command only once. Child tasks shall acquire a logical resource for locking.

## CLI

For example, creating continuous queue of jobs on a system:

### 1. Parent Task: 

```
autolite task create job-queue --continuous \
    --condition '-z `autolite task read job-queue --recursive | grep resources:<system>`' \
    --command "./daily-setup"
```
* `--continuous` is set so this task would run every minute.
* `--condition` is set to non-acquired system, which will subsequently be inherited by the child-tasks.
* `--command` is defined to run every time there is available system, and perform daily setup (_e.g._, pull latest from git).

### 2. for each Job: 

```
autolite task create 1st-job --inherit job-queue --command "./1st-job-exe" --once
autolite task create 2nd-job --inherit job-queue --command "./2nd-job-exe" --once
...
```
* `--inherit` **\[WIP\]** specifies the name of the parent task, set the parentage and copies parent's attributes.
* `--command` overrides parent's command with specific task command. Every autolite `<exe>` receives the task's name as env var AUTOLITE_TASK_NAME. This `<exe>` needs initally to: `autolite task set <name> resource <system>` **\[WIP\]**, so other tasks won't interrupt. Resource shall be released at end of run.
* `--once` **\[WIP\]** is set so this task would run only if it never ran before (LAST is empty).

### 3. Enhancement for System Pool

Many cases require paralleling the queue to gain speed (sometimes refereed as "Herd Mode"). Recommended implementation is to regard the entire system list as the pool; for multiple pools use multiple Db's. 

1. Parent task defines it's condition in regard to listed systems:
```
... task create job-queue \
    --condition '-n "autolite task read job-queue --recursive --not-holding `autolite system list -1 | xargs`"' 
...
```
2. Child tasks choose from released systems:
```
... task create Nth-job ... \
    --command './Nth-job-exe "autolite task read job-queue --recursive --not-holding `autolite system list -1 | xargs`"'
...
```
