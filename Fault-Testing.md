We are going to see what happens when one volume goes down. Disable the network adapter on dfs01

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/93fd1ab8-07dd-4243-9b74-2e36a83da146)

Now switch to wks01, open powershell and run ls on ```\\dfs02-firstname\dfs2``` ```\\firstname.local\dffshare\SYS265``` and ```\\dfs01-firstname\dfs1```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/d857294e-895e-494f-94a1-d5b658996ceb)

Notice that even though dfs1 is down, we can still access the same contents on dfs2 or on jacob.local because the contents are replicated.

Run the following commands now:

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/7e753804-efdd-4487-a807-6a8de179c815)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/99657cc4-19b3-4991-ab1b-1b65bff79f12)

Replication works the other way too. Files created on dfs2 will replicate to dfs1 (if it is down). This helps assist in fault recovery