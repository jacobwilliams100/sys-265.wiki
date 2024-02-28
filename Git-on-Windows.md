# Installation

GIT does not come with Windows by default.

Go to https://git-scm.com/download/win and download, run the latest installer. The default installation settings are fine.

Find and run Git Bash, it should be in the start menu now

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/ae48cde3-5c9c-404b-bb7e-8c824be8311a)

# Cloning

Change directories with ```cd Desktop/``` and pull from the repo with ```get clone (your repo URL)```

Once again, you will need to log in if your repo is private.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/04ac4010-2f09-47a1-9ab9-eae26cf85fd7)

The repo will appear where you designated in the previous step. Desktop in this case

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/52959dcc-422f-4a3f-bcbe-359e14fd12a7)

# Using Git

Make a new directory with ```mkdir MGMT0```

and in it, create a ```README.md``` file, and add some arbitrary content to it. We will add the text "hostname"

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/63ea3c83-ebe3-4c91-a2d5-837c31e22cff)

Follow the same sequence of steps from [[Git on Linux]] to add, commit, and push. You can use tokenized access like on Linux. If you don't, the Windows version of Git will have you log in via web browser. Either way works.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/b3b397e9-1c16-4ed1-8f32-50326fca64dd)

Check your Github. The new mgmt01 folder, with readme and the content you added should be visible!
![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/c70004df-ab58-46d6-9661-88fa40ca53d4)

# Updating docker01

The repo is now outdated on docker01! go on there and simply run ```git pull```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/5f139437-2a39-4b8e-a577-db1442e34b70)

It's now up to date with the repo. It's that easy!