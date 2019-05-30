## Quick Start

** consider to use gitlab instead **

change remote origin

```
git remote set-url origin https://xxxx.com/xxxxxx/
```


check GIT version

`# git –version `

git version 1.8.3.1

### need to setup correct git user account in Linux or Unix

create the user by using useradd

```
useradd -m -s /bin/bash username
passwd username
```

add user to the git group ( common projects group )

```
useradd -a -G git [username] or
usermod [username] -aG git
```

to create new git repository, it is required to use “git” user account (git/abcd@xxxx) for common projects, users under git group could access the git repository
under the /home/git
example, create the “dummy.git” repository

```
mkdir dummy.git
cd dummy.git
git init –bare
```

to access the git repository by using git clone [username]@[git_server_ip]:/home/git/dummy.git
also need to help user to set their git profile
add user to the wheel group for sudo

```
usermod [username] -aG wheel
su [username]
sudo git config –global user.name “name”
sudo git config –global user.email “email”
```

## Resources

gitkraken

https://www.gitkraken.com/download/windows64

sourcetree

https://www.sourcetreeapp.com/

fix clone git:

https://github.com/componentjs/component/issues/610