# Content

This page contains example implementations of `autolite`.

1. [Job Queue](#1.-Job-Queue-(In-Design))

***

# 1. Job Queue (In Design)

A job queue is a list of tasks, executed once in the order submitted. The design with `autolite` is to have a main parent task which specify the schedule and system pool. All "jobs" shall be child-tasks inheriting schedule and conditions from the parent, executing specified command only once. Child tasks shall acquire a logical resource for locking.

## CLI

For example, creating continuous queue of jobs on a system:

### 1. Parent Task: 

```
autolite task create job-queue --continuous --condition '-z `autolite task read job-queue -r | grep resource:<system>`' --command "./daily-setup"
```
* `--continuous` is set so this task would run every minute.
* `--condition` is defined by free systems, which will subsequently be inherited by the child-tasks.
* `--command` is defined to run every time there is available system, and perform daily setup (_i.e._, pull latest from git).

### 2. for each Job: 

```
autolite task create 1st-job --inherit job-queue --command "./1st-job-exe" --once
autolite task create 2nd-job --inherit job-queue --command "./2nd-job-exe" --once
...
```
* `--inherit` **\[WIP\]** specifies the name of the parent task, set the parentage and copies parent's attributes.
* `--command` overrides parent's command with specific task command. Every autolite `<exe>` receives the task's name as named arg `task=<name>`, added to args specified by user. This `<exe>` needs initally to: `autolite task <name> acquire <system>` **\[WIP\]**, so other tasks won't interrupt. Reaource shall be released on task end.
* `--once` **\[WIP\]** is set so this task would run only if it never ran before (LAST is empty).

### 3. Enhancement for System Pool

In many use-cases there is need for paralleling the queue, to gain speed. This sometimes is refereed as "Herd Mode". For this purpose, parent task need to define it's condition in regard of multiple systems and, child tasks need to choose from the current released systems.
* `export JOB_QUEUE_SYSTEMS="sys1 sys2 ... sysN"`
* `... create job-queue --condition '-n "./released-systems job-queue $JOB_QUEUE_SYSTEMS"' ...` where **./released-systems** is:
```
name=$1 ; shift 1
sys=$1
while -n "$sys"
    any="$any resources:$sys"
    shift 1 ; sys=$1
do
    if [ -z "autolite task read $name -r | grep resource:$sys" ]
    then
        released="$released $sys"
    fi
    sys=$1 ; shift 1
done
echo $released
```
* `... create Nth-job ... --command './Nth-job-exe "./released-systems $JOB_QUEUE_SYSTEMS"' ...`




