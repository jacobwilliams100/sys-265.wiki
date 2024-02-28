# SSH Hardening

This section will be completed on the VMs web01(centos 7) and docker01 (ubuntu)

### Installing Git on CentOS

run ```sudo yum install git``` and then use ```git --version``` to check the install

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/e96195fa-9631-459a-8788-0d0ebd8b1782)

Run the following commands to configure your name and email for Git

```git config --global user.name (name)````

```git config --global user.email (email)```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/8cc18af4-e824-43bd-971e-03b76ebcac10)

Now we can clone the repo with ```git clone (your repo URL)```

# Repo Changes

Run the following commands to set up a new centos7 directory for the purpose of hardedning SSH

```mkdir -p Linux/ {public-keys,centos7}```
```cd linux/```
```nano centos7/secure-ssh.sh```

Add the following code, save and exit

```
#secure-ssh.sh
#author yourname
#creates a new ssh user using $1 parameter
#adds a public key from the local repo or curled from the remote repo
#removes roots ability to ssh in
echo "ALL YOUR CODE GOES HERE"
```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/bacd2f99-262b-4f84-8079-4ea36d96649a)

Now do:

```chmod +x centos7/secure-ssh.sh```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/a709b8cb-e1ed-4558-819e-c3849484d527)

Push these changes! Don't forget about the token-based access.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/c0c6f7c2-e8d6-42ec-a9e3-50096f8de9e9)

# RSA Keypair

make a directory for public keys in the folder

```mkdir public-keys```

enter the directory: ```cd public-keys```

Generate a keypair: ```ssh-keygen -t rsa -C "sys265"

The default directory is fine, set a password though.

copy the PUBLIC KEY ONLY into the repo (NOT THE PRIVATE KEY!!)

```sudo cp ~/.ssh/id_rsa/.pub .```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/f01fba22-7f6c-4f3a-9fc7-724610ad365b)

Once again, push the changes!

# Updating to docker01

We need to clone this updated repo to docker01. Switch over, make sure you are in the repo's local directory and run ```git pull```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/2f1da48b-70d2-4f31-9488-a31c760ca31c)

# Creating Private Key - Only User

We will create a user who can only log in via RSA Private Key. Your filepaths will likely be different from mine. Run:

```sudo useradd -m -d /home/sys265 -s /bin/bash sys265```

```sudo mkdir /home/sys265/.ssh```

```sudo cp public-keys/id_rsa.pub /home/sys265/.ssh/authorized_keys```

```sudo chmod 700 /home/sys265/.ssh```

```sudo chmod 600 /home/sys265/.ssh/authorized_keys```

```sudo chown -R sys265:sys265 /home/sys265/.ssh```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/d1466a89-edac-4921-8013-208456ac11a4)

### Testing

Switch to web01, and try to SSH into docker01 using the new sys265 user. If you set a password for the key, you will need it. Otherwise, it will just let you in. This login is possible because docker01 has the private key.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/61412d56-727f-4bc3-9c39-e6a7270f2462)

# Scriptifying this Process

We are going to use [[Bash Scripting]] to turn this process into a convenient script!

Go back into docker01 and ```nano centos7/secure-ssh.sh```

Add the following lines, then save and quit:

```
username=$1
useradd -m -d /home/$username  -s /bin/bash $username
mkdir /home/$username/.ssh
#mkdir /home/$username/.ssh/authorized_keys
cp /home/jacob/SYS-265/public-keys/id_rsa.pub /home/$username/.ssh/authorized_keys
chmod 700 /home/$username/.ssh
chmod 600 /home/$username/.ssh/authorized_keys
chown -R $username:$username /home/$username/.ssh
echo "DONE"
```

This turns the user creation process from the previous step into a script. You can also find the script on this repo:

https://github.com/jacobwilliams100/sys-265/blob/main/linux/centos7/secure-ssh.sh

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/546104f5-4d31-4f77-b844-013e98da438f)

Now run the script with ```sudo ./secure-ssh.sh (username)``` (the sudo is necessary)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/9fc3933f-9118-4d8e-99e9-ffa7e1b34dd9)

### Testing

Switch back to web01, and follow the SSH login testing method from the earlier step, but with the new user you created

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/83eeb9e0-81d5-41bd-a4af-56b08ae8c117)

If you entered a passphrase during the key generation step, you will need to enter that. Otherwise, it should just let you in.

Now that it works, go back to docker01 and push the new version of secure-ssh.sh to GitHub!

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/1c766d32-bff6-492d-ab4b-72ee060703e2)
