# Linux Notes: Scheduling One-Time Tasks with `at` and systemd Timers

## 1. Scheduling One-Time Tasks with `at`

The `at` utility allows you to schedule a command or job to execute once at a specific time in the future, without configuring a recurring `cron` job.

Unlike `cron`, which is primarily used for recurring tasks, `at` is designed for one-time execution.

### 1.1 Scheduling a Job

Example: Schedule a job to run at 10:30 PM.

```
$ at 22:30
at> myjob
```

- `at 22:30`: Starts an interactive session to schedule a job for 10:30 PM.
    
- `at>`: Prompt where you enter the commands to execute.
    
- `myjob`: Example command that will run at the scheduled time.
    
- `CTRL+D`: Ends input and submits the job for scheduling.
    

The `at` utility reads commands from standard input. You can enter multiple commands before pressing `CTRL+D`.

Example with multiple commands:

```
$ at 22:30
at> echo "Backup started" >> /tmp/backup.log
at> /usr/local/bin/backup.sh
at> echo "Backup finished" >> /tmp/backup.log
```

Press `CTRL+D` to submit the job.

### 1.2 Managing Scheduled Jobs

Once a job has been scheduled, you can use the following commands to manage it.

|Command|Explanation|
|---|---|
|`atq`|Lists pending jobs scheduled with `at`.|
|`atrm <job_id>`|Removes a scheduled job using its job ID.|
|`at <time>`|Schedules a job for a specified time.|
|`at <time> <date>`|Schedules a job for a specific time and date.|

Example: Schedule a job for a specific date.

```
$ at 22:30 30.09.26
at> /usr/local/bin/myjob
```

- `22:30`: Execution time.
    
- `30.09.26`: Date in `DD.MM.YY` format.
    
- `/usr/local/bin/myjob`: Command to execute.
    

Example: List and remove jobs.

```
$ atq
2   Sun Oct  4 22:30:00 2026 a user

$ atrm 2
```

- `atq`: Displays pending scheduled jobs, including their IDs and execution times.
    
- `atrm 2`: Removes job number `2` from the queue.
    

Key takeaway

Use `at` for one-time scheduled tasks and `cron` for recurring tasks. The `atq` and `atrm` commands let you inspect and remove pending jobs.

## 2. systemd Timer Equivalents

systemd provides an alternative to `at` through transient timer units created using `systemd-run`.

A transient unit is a temporary systemd unit created dynamically at runtime rather than through a permanent unit file.

### 2.1 Scheduling a Job at a Specific Date and Time

Example: Execute a command on August 14, 2022, at 6:00 PM.

```
# systemd-run --on-calendar='2022-08-14 18:00' /bin/echo this is a test
```

Example output:

```
Running timer as unit: run-rbd000cc6ee6f45b69cb87ca0839c12de.timer
Will run service as unit: run-rbd000cc6ee6f45b69cb87ca0839c12de.service
```

Explanation:

- `systemd-run`: Creates and starts a transient systemd unit.
    
- `--on-calendar`: Specifies the calendar date and time when the timer should activate.
    
- `/bin/echo this is a test`: Command that the service executes when triggered.
    
- `.timer`: The transient timer unit responsible for scheduling execution.
    
- `.service`: The transient service unit that runs the actual command.
    

The timer and service are separate units. The timer determines when the job runs, while the service determines what runs.

Important: When using `--on-calendar`, include a future date along with the time if you want a one-time execution. Specifying only a time can result in the timer triggering every day at that time.

### 2.2 Scheduling a Job Using a Time Offset

You can also schedule a task relative to the current time using `--on-active`.

Example: Run a command 30 minutes from now.

```
# systemd-run --on-active=30m /bin/echo "Task executed"
```

Common time offsets include:

|Offset|Meaning|
|---|---|
|`30s`|30 seconds from now|
|`5m`|5 minutes from now|
|`2h`|2 hours from now|
|`1d`|1 day from now|

`--on-active` is useful when the exact calendar time is unimportant and you only need a relative delay.

### 2.3 Viewing Scheduled Timers

```
# systemctl list-timers
```

This command lists active systemd timers, including transient timers created by `systemd-run`.

Typical output columns include:

- NEXT: Next scheduled activation time.
    
- LEFT: Time remaining until the next activation.
    
- LAST: Previous activation time.
    
- PASSED: Time elapsed since the previous activation.
    
- UNIT: Name of the timer unit.
    
- ACTIVATES: Service unit activated by the timer.
    

Note that a timer may disappear after its one-time job has completed, depending on its lifecycle and configuration.

## 3. Timer Units Running as Regular Users

By default, the systemd timer examples discussed earlier run as root. However, you can also create and execute timers as a regular user.

This is useful when scheduling tasks that do not require administrative privileges.

### 3.1 Creating a User Timer

Use the `--user` option with `systemd-run`.

Example: Schedule a command to run in 30 minutes as the current user.

```
$ systemd-run --user --on-active=30m /bin/echo "User task executed"
```

- `--user`: Creates the transient unit under the current user's systemd manager instead of the system manager.
    
- `--on-active=30m`: Schedules the task to execute 30 minutes after the timer is activated.
    
- `/bin/echo`: Command executed by the service.
    

### 3.2 User Manager and Logout Behavior

A regular user's systemd manager is generally associated with their login session.

This introduces two important behaviors:

- Logging out before execution: The timer may not start if the user logs out before it fires.
    
- Logging out during execution: The service may terminate if the user logs out before it completes.
    

This can be problematic for long-running tasks or jobs scheduled to run after the user has logged out.

### 3.3 Keeping the User Manager Running with `loginctl enable-linger`

To keep a user's systemd manager running after logout, enable lingering.

Example: Enable lingering for the current user.

```
$ loginctl enable-linger
```

Example: Enable lingering for another user as root.

```
# loginctl enable-linger user
```

- `loginctl`: Command-line utility for interacting with systemd's login manager.
    
- `enable-linger`: Configures the system to keep the specified user's systemd manager running independently of an active login session.
    
- `user`: The username of the account for which lingering is enabled.
    

With lingering enabled, the user manager can continue running timers and services after logout. This makes user-level timers suitable for background tasks that need to execute independently of an interactive session.

Key takeaway

Use `systemd-run --user` to schedule tasks under a regular user's account. Use `loginctl enable-linger` when those tasks must continue to run after the user logs out.