# Running cron jobs at the user level 

We can run cron jobs at the user level using two different methods:
- specifying the user in the system crontab file
- setting up a crontab file as a specific user

In our case, the former seems like a good option, however both methods will be covered. 

This is a high level overview to get us started, but more info can be found on the [official Ubuntu page](https://help.ubuntu.com/community/CronHowto). Some pointers on best practices can be found [here](https://sanctum.geek.nz/arabesque/cron-best-practices/) as well.

## Specifying the user that executes a cron task in the system crontab file

First, open the contents of the system crontab file using a text editor. It will be located at `/etc/crontab`.

The contents of the file should look just like this:
```
# /etc/crontab: system-wide crontab
# Unlike any other crontab you don't have to run the `crontab'
# command to install the new version when you edit this file
# and files in /etc/cron.d. These files also have username fields,
# that none of the other crontabs do.

SHELL=/bin/sh
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

# m h dom mon dow user  command
17 *    * * *   root    cd / && run-parts --report /etc/cron.hourly
25 6    * * *   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.daily )
47 6    * * 7   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.weekly )
52 6    1 * *   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.monthly )
```
`#` symbols represent comments
`m` : minute(s)
`h`: hour(s)
`dom`: day of month(s)
`mon`: month(s) 
`dow`: day(s) of week
`user`: the user that executes the command
`command`: the command to be executed

To better understand how the timings work, see "Crontab Lines" section [here](https://help.ubuntu.com/community/CronHowto). 

Let's examine the following line from the crontab file:
`17 *    * * *   root    cd / && run-parts --report /etc/cron.hourly`

The first 5 columns say that the command located in the last column will execute the files in `/etc/cron.hourly` on the 17th minute of every hour of every day of every month of every day of the week. This is why scrape-util runs every 17 minutes past the hour. The 6th column specifies the user that the command will be executed as.  

**Running Cronjobs at a Custom Time Step:** If we need to run the cronjob at every x minutes or hours, we can use the `*/{STEP}` value in any of the columns. For example, to run a cronjob every 5 minutes, a line in our
crontab file would look like this:

```
*/5 *   * * *   root    /home/ryan/Programming/test_cron_job/cron.py >> /home/ryan/Programming/test_cron_job/system_cron_job_output.txt
```
More info on using custom time steps can be found [here](http://www.thegeekstuff.com/2011/07/cron-every-5-minutes/).

We can add more lines following the exact same format. Specify the time(s) when you want the command to execute as a desired user. 

In order to run python scripts, the python scripts themselves must contain `#!/usr/bin/env python` located at the first line and the script **must be executable**. When specifying paths to files, use absolute paths. The following line is an example of what can be added the system crontab file.
```
  * *   * * *   ryan    /home/ryan/Programming/test_cron_job/cron.py >> /home/ryan/Programming/test_cron_job/system_cron_job_output.txt
```
The above line translates to running the file `cron.py` located at `/home/ryan/Programming/test_cron_job/` as user `ryan` at every minute of every hour of every day of every month of every day of the week. The second half of the command `>> /home/ryan/Programming/test_cron_job/system_cron_job_output.txt` just takes the output of cron.py and appends it to a text file. This is useful for logging.

Placing scripts into the `cron.hourly`, `cron.daily`, and `cron.monthly` execute commands as root by default. Instead we can place our scripts in an agreed upon folder, and add the appropriate lines to the system crontab file. 

## Setting up a user specific crontab file

Setting up a specific user crontab consists of the following steps:
1. logging in to that user
2. type `crontab -e` to open the user specific crontab file in a text editor
3. adding the same type of lines to the crontab as mentioned above with the exception of **user**, which is omitted because it is implied

## Checking to see if your cron job ran
There are several ways to confirm if your cron job has run.
1. `ps -ef | grep "name of script` <- if the script shows up at the time when it should've run, then it ran
2. `tail -f /var/log/syslog` if you have sudo permissions to view the last 10 lines of the sys log. The process should show up here if you check at the time of execution. 

## Other Notes
When we have tasks that should be executed by a specific user, it is recommended to create said user, and specify it in the system crontab file. 

If a command is too long to execute, it should be placed in a script file instead of cluttering the crontab file.