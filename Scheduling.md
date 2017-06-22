# Overview

Job scheduling allows you to setup automatic backups for your Jobs based on a Daily, Weekly and Monthly routine. In order for Tarsnap GUI to be able to achieve this, it has to register itself with the system's scheduler and run as often as needed in order to reliably check whether any of the Jobs need to be executed or not, based on how many days have elapsed since the last execution for each cadence category. For sakes of simplicity, portability and ease of use, the Daily, Weekly and Monthly timestamps are the same for all Jobs. For the same reasons, after enabling automatic Job backups, Tarsnap GUI will backup all scheduled Jobs immediately and then adjust each cadence timestamp accordingly and then promptly quit. Next time when the system scheduler runs Tarsnap GUI, the application will test each scheduled Job against previous timestamps and execute only the necessary ones, update the cadence timestamps and then quit. This way we don't need a daemon, applet or otherwise to be always running in the background and hog on your precious system resources. More on this in the following sections.

# Quick start
Since version 1.0 automatic Job scheduling can be easily enabled on macOS using the Launchd daemon and *Unixes sporting the crond daemon, without any manual tinkering. After you've installed Tarsnap GUI, created a Tarsnap account and added a couple of Jobs (you can use the default ones suggested to you on first run), all you need to do to enable automatic Job scheduling is to head to the Settings page and click on Enable Job scheduling button.
![](http://i.imgur.com/cgWwSN6.jpg)
Once clicked, you will be greeted with the following prompt:
![](http://i.imgur.com/iHBO3Lm.jpg)
Clicking on Yes, will register Tarsnap GUI with Launchd service on macOS to run daily at 10am and run any scheduled Jobs according to the planned intervals. Now let's enable scheduling for a couple of Jobs individually. We'll aim for Daily backups for the Desktop directory and Monthly for Movies. You can do so in the Options page for each Job.
![](http://i.imgur.com/pq5Vwp3.jpg)
![](http://i.imgur.com/6kKmzYC.jpg)

Next time when the automated backup schedule will fire, all of the Jobs that have scheduling enabled will be backed up and a different timestamp will be kept on record for the Daily, Weekly and Monthly routines. From then on your Jobs will be backed up accordingly every-time Tarsnap GUI is invoked by the system scheduler or manually via the `--jobs` parameter. On MacOS this happens every day at 10am and on crond enabled Unixes every 30 minutes. We recommend enabling `Show desktop notifications` and `Save Console Log` options in Settings -> Application so that you'll be notified when Tarsnap is working on your system as well as keep a detailed Console log on record. The Journal log is keeping track of scheduled activity too. For more on this as well as how to manually adjust when scheduled Tarsnap GUI is fired proceed to the following section.

# System integration & manual adjustments

# Troubleshooting & FAQ