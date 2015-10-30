This page collects ideas and other cool things that Tarsnap GUI could or should do.


-   After an on-demand backup has been completed, turn the backup button
    into a “make job” button that creates a job out of the current
    Backup view selections. (maybe use QToolButton)
-   ~~Add a “backup all” button to the Jobs view, that backs up all of the
    Jobs sequentially in one shot. (at the moment the user can select
    all jobs and right click -&gt; backup)~~
-   Backup Journal: We need some view (in Help maybe or accessible
    from there) that enables the user to review a log of the backups
    done via Tarsnappy. That log could be either a file or in the
    Sqlite DB. Also need a method to clear the Journal. \[partially done
    via the Console log, need to figure out persistence of that next\]
-    ~~Based on the Backup Journal, we could implement
    backup queueing, enabling the user to start several backups and have
    them execute sequentially in a queue fashion without further
    user interaction.~~
-    ~~Redirect QDebug output to the Console log in Help.
    Carefully take into consideration the previous two Journal
    items.~~
-   ~~Can we cancel a backup once it has initiated? If yes at
    which step(s).~~
-   ~~Ability to automatically backup a job(possible approaches include
    using a daemon, inotify(QFileSystemWatcher), cron jobs).~~
-   Use symmetric encryption to protect the machine key used locally(see
    tarsnap-keygen --passphrased). And possibly the web credentials when
    they’re going to be used to grab account info. Do we really need to
    password protect the keys for Tarsnappy? Is this too much trouble
    without using the local OS creds store? Maybe wait until user
    feedback demands this.
-   ~~Setting to ignore system and/or dot files(.DS\_Store on OS
    X, etc..). Global setting and possibly per individual backup/job?~~
-   Add alternate timestamp formats in Settings(20.01.2015\_18:51:36 ,
    20/01/2015/18:51:36 , 01/20/2015 , etc..) and allow the user to
    select which ever he/she likes.
-   ~~Job restore mechanism on fresh installations. Currently job archives
    are of the *Job\_%Jobname%\_timestamp* format. We can reconstruct
    jobs based only on that piece of knowledge with
    careful consideration. However we aren’t going to be able to restore
    job settings without an actual backup of the persistent store db to
    tarsnap remote. Maybe also offer to “bind” existing archives that
    match a job’s name format, when adding a new job?~~
-   Relating to the previous item, would it make sense to backup the
    PersistentStore on Tarsnap(regularly or on demand) so that Jobs
    along with their settings can be easily restored?
-   ~~Implement partially checked item support for the FilePicker
    tree view. All parent directories that have at least a child item
    checked should be set to partially checked. Parents that have all
    child items checked should in turn be also fully checked. Apparently
    this is not an easy feature to implement
    into QFileSystemModel/QTreeView.~~
-   ~~Maybe defer removal of Archives in the UI upon a delete operation
    until the actual backend task has been confirmed(possibly visually
    disable the affected items until that). If an error occurs with a
    delete currently, the UI can’t recover unless a refresh is done in
    say the Browse view.~~
-   Make the Job prefix(currently “Job\_”) customizable via Settings
-   ~~Visually indicate archives that belong to a job in the Archives tab. Also add quick jump to job details from there.~~
-   It would be nice if tarsnap-gui could automatically find existing keys. In particular,
    1. I ran the setup wizard
    2. I ran it again, with a non-advanced setup, and said I already had a key
    3. it prompts me to locate the machine key. I can manually select ~/.local/share/Tarsnap Backup Inc/blah_2015-06-03-14-46-43 , but it would be nice if it automatically selected this. (or at least, auto-detected it and asked me to confirm it's the correct key).

    (I don't expect the GUI to search every directory, but I think that checking its default directory would be a nice thing to add)

_*striked items have been implemented_