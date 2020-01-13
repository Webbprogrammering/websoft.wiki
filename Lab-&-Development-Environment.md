You need a set of basic development tools. You can use those as proposed below, or choose your own liking.



## General setup

These are the tools you will need to enter the course.



### Texteditor

You need a texteditor or a more advanced Integrated Development Environment (IDE). A plain texteditor will suffice, for example [Atom](https://atom.io/) or [Visual Studio Code](https://code.visualstudio.com/).



### Git

You need the code versioning system [Git](https://git-scm.com/). I propose you work in a terminal, but the GIT GUI might also work.

You should configure your installation of Git, that is to identify yourself as the one that have changed the code. This is done in the terminal.

```
git config user.email "your@email.somewhere"
git config user.name "Your Name"
```

You can get some help to [set up Git](https://help.github.com/en/github/getting-started-with-github/set-up-git) in the help section.



### GitHub

[GitHub](https://github.com/) is a website offering hosting of Git repos and additional services. You should create your own personal account on GitHub. You will need it to create your own git repo for the course.



### Fork the course repo

Lets create your own copy of the course repo. Start by login to GitHub with your new user. Then move onto the [course repo](https://github.com/Webbprogrammering/websoft).

Find the button named "Fork", usually up to the right. Click on it to fork (copy) the course repo into your own account.

There are more information about [forking a repo](https://help.github.com/en/github/getting-started-with-github/fork-a-repo) in the help section.



### Clone your version of the course repo

Once you have Git installed, and you have forked the course repo, then you can clone your own version of the to your local harddrive.

Go to your repo, find the button labeled "Clone or Download". Open up your terminal and clone the repo. It will initially be easiest to use `https` as the cloning method. Feel free to use `ssh` if you understand what needs to be configured.

Change `YOUR-ACCOUNT` to your own account name.

```
git clone https://github.com/YOUR-ACCOUNT/websoft.git
cd websoft
```

The course repo contains a folder named `example/`, check it out to see what it contains.



### Create a working directory in the repo

**Note.** Do not change any of the existing files in the repo. That prevents you to get an updated version of the course repo.

Instead, make your own directory `work/`, in the repo, and save all your files and example programs. You can then copy examples into work and play around and change them as you wish.


<!--

### Push your own changes to the repo.

### Get updated course repo

There may be updates to the course repo and you can retrieve those update to your local version of the repo lite this.

```
# Change directory to the repo
git update
```

Remember to do this before you start working on each new course section.
-->

<!--
### Create your own course repo on GitHub (optional/advanced)

You may create your own course repo to host your own work all throughout the course. The suggestion is to make the repo private to protect you from unwanted copying of your solutions.

__Setup new github repo, change that to its master__
__Show how one can get updates from the source__
<!--


<!--
## Section 1: Additional tools

The following tools are needed to carry out the tasks in this section.
-->