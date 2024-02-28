# SSH Hardening

This section will be completed on the CentOS 7 VM web01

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








