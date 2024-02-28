# GIT

The docker01 Ubuntu VM comes with git preinstalled, but you can get it with ```sudo apt install git```

# Cloning

Run ```git clone (your repository)```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/fabb5849-ffab-40e6-bf9f-0a1a47cbdbf6)

If the repo is private, you will need to enter your GitHub username and password

# Docker Directory

You will need to create a directory to hold docker01's docker project files. run ```mkdir docker01``` and use ```mv``` to move the files into the directory.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/16b78b72-b2d9-40bc-80c9-c26c0e72acd4)

# Adding Stuff

run ```echo docker configuration >> README.md``` to make a change to README.md

run ```git add .```

run ```git status```

You will see the status of the changes.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/d185dc24-a734-457d-966d-2bf85fb6e308)

# Tokenized Access

GitHub has deprecated password access and you will need to generate a token for access instead. A classic token will be fine

https://github.com/settings/tokens/new

Give the token the permissions you need, generate it, and copy it to your clipboard.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/7bfb8380-0f15-47c3-b00f-fa71ed0e9f7f)

# Pushing Commits

run ```git push``` to sent the committed changes to the github repo. Use your new token at the password prompt.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/25018f13-f50e-456a-aa8b-b294409a48b9)

You should be able to see the changes you committed now, check your GitHub page!

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/250ef0be-24ed-4c18-b7ce-b319cbccae8f)

# Cloning

Cloning is basically the reverse of pushing. It copies files from the repo to the local computer. Let's test it now.

Delete the readme with ```rm README.md```

Run '''git checkout .``` to recover the file by cloning

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/3547a3e1-fc30-457c-9fbe-40eb26df690a)




