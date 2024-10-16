# Setup Grid Cert (Optional)

https://alice-doc.github.io/alice-analysis-tutorial/start/cert.html#convert-your-certificate-for-using-the-grid-tools

https://alice-doc.github.io/alice-analysis-tutorial/building/custom.html

# Install O2 Physics

## Ubuntu 22.04

```
sudo apt update -y
sudo apt install -y curl libcurl4-gnutls-dev build-essential gfortran libmysqlclient-dev xorg-dev libglu1-mesa-dev libfftw3-dev libxml2-dev git unzip autoconf automake autopoint texinfo gettext libtool libtool-bin pkg-config bison flex libperl-dev libbz2-dev swig liblzma-dev libnanomsg-dev rsync lsb-release environment-modules libglfw3-dev libtbb-dev python3-dev python3-venv python3-pip graphviz libncurses-dev software-properties-common gtk-doc-tools
```

### Install AliBuild

```
sudo add-apt-repository ppa:alisw/ppa  
sudo apt update
sudo apt install python3-alibuild
```

### Prep & Install:

```
mkdir -p ~/alice
cd ~/alice
aliBuild init O2Physics@master
alienv list
aliBuild build O2Physics
```

Time it took to install:

- 1 hour - for initial downloads
- 2 hours for o2daily on all cores
- 7 hours for o2 physics with -j 2

### When done:

```
...
==> Updating repositories: done
==> Compiling O2Physics@master (use --debug for full output): done
Development package O2Physics does not need rebuild

==> Build of O2Physics successfully completed on `BBarsch-NB1'.
    Your software installation is at:

      /root/alice/sw/slc9_x86-64

    You can use this package by loading the environment:

      alienv enter O2Physics/latest-master-o2

==> Build directory for devel package O2Physics:
    /root/alice/sw/BUILD/O2Physics-latest/O2Physics
[root@BBarsch-NB1 alice]#
```

```
alienv enter O2Physics/latest
```

Now you run simulations...see: https://github.com/ChpcTraining/O2Physics/wiki/Running-Tutorial-Simulation

### O2 Physics Compile Images:

```
aliBuild build O2Physics
```

O2 Daily compile:

![image](https://github.com/user-attachments/assets/823ea932-e072-4778-bc6a-f5fdc703f88f)


![image](https://github.com/user-attachments/assets/f58448a7-370f-409f-8619-377f0495941e)

Crashed, too much memory used all the cores and memory maxed out

```
aliBuild buil O2Physics -j 2:
```

![image](https://github.com/user-attachments/assets/c7b177ee-41c2-4c8b-91a9-e24d1f2d29f7)

See [log_ubuntu_1.txt](https://github.com/ChpcTraining/O2Physics/blob/newbranch/dev/log_ubuntu.md)


See:

https://aliceo2group.github.io/analysis-framework/docs/gettingstarted/installing.html

## WSL Alma9

As root:

```
dnf install -y epel-release dnf-plugins-core
dnf update -y
dnf config-manager --set-enabled crb
dnf group install -y 'Development Tools'
cat << EOF > /etc/yum.repos.d/alice-system-deps.repo
[alice-system-deps]
name=alice-system-deps
baseurl=https://s3.cern.ch/swift/v1/alibuild-repo/RPMS/o2-full-deps_el9.x86-64/
enabled=1
gpgcheck=0
EOF
dnf update -y
dnf install -y alice-o2-full-deps alibuild
```

```
mkdir -p ~/alice
cd ~/alice
aliBuild init O2Physics@master
alienv list
aliBuild build O2Physics -j 6
```

```
...
==> Updating repositories: done
==> Compiling O2Physics@master (use --debug for full output): done
Development package O2Physics does not need rebuild

==> Build of O2Physics successfully completed on `BBarsch-NB1'.
    Your software installation is at:

      /root/alice/sw/slc9_x86-64

    You can use this package by loading the environment:

      alienv enter O2Physics/latest-master-o2

==> Build directory for devel package O2Physics:
    /root/alice/sw/BUILD/O2Physics-latest/O2Physics
[root@BBarsch-NB1 alice]#
```

```
alienv enter O2Physics/latest
```

Preferred:

```
alienv enter O2Physics/latest ninja/latest
```

### Check resources for alibuid



Your CPU is an Intel Core i7-10810U with 6 cores and 12 threads. Each core has 2 threads (hyperthreading is enabled), and you have 12 logical processors (CPU(s)).

```
lscpu
free -h
```

```
               total        used        free      shared  buff/cache   available
Mem:            24Gi       1.0Gi        21Gi       0.0Ki       2.4Gi        23Gi
Swap:          7.0Gi       525Mi       6.5Gi
```

You have 24GB of RAM available, which is more than sufficient for the recommendation of 2GB per core. With 6 cores, the recommendation would be 12GB, and you have double that, meaning you should have no issues with memory during the O2Physics compilation process.

You can compile with multiple jobs using the -j option for make. For example, you could use all 12 threads like this or more conservative only 6.

# Fork O2Physics Repo

```
https://github.com/AliceO2Group/O2Physics/fork
```

```
cd ~/alice/O2Physics
git remote -v
```

```
[root@BBarsch-NB1 O2Physics]# git remote -v
upstream        https://github.com/AliceO2Group/O2Physics (fetch)
upstream        https://github.com/AliceO2Group/O2Physics (push)
```

```
git remote add origin git@github.com:ChpcTraining/O2Physics.git
```

```
[root@BBarsch-NB1 O2Physics]# git remote -v
origin  git@github.com:ChpcTraining/O2Physics.git (fetch)
origin  git@github.com:ChpcTraining/O2Physics.git (push)
upstream        https://github.com/AliceO2Group/O2Physics (fetch)
upstream        https://github.com/AliceO2Group/O2Physics (push)
```

Assuming keys are setup:
```
git fetch origin
```

# Making Changes

First create a new branch and push changes to origin (forked/cloned repo):

```
git switch -c newbranch
```

Edit README.md file

```
git commit -a -m "first commit"
```


Only first time:

```
git push --set-upstream origin newbranch
```

```
[root@BBarsch-NB1 O2Physics]# git push --set-upstream origin newbranch
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 12 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 303 bytes | 303.00 KiB/s, done.
Total 3 (delta 2), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
remote:
remote: Create a pull request for 'newbranch' on GitHub by visiting:
remote:      https://github.com/ChpcTraining/O2Physics/pull/new/newbranch
remote:
To github.com:ChpcTraining/O2Physics.git
 * [new branch]        newbranch -> newbranch
branch 'newbranch' set up to track 'origin/newbranch'.
[root@BBarsch-NB1 O2Physics]#
```

## Workflow

Now you can push any local changes to your fork:

```
git push origin main
```

Fetch updates from the original repository (upstream):

```
git fetch upstream
```

Merge updates into your local branch (usually main):

```
git merge upstream/main
```

Push Changes to Your Fork, after making local changes, commit them and push to your fork:

```
git add .
git commit -m "Describe your changes"
git push origin main
```

# Resources

https://indico.cern.ch/event/1459364/timetable/

![image](https://github.com/user-attachments/assets/7808b4da-7d52-4652-8a55-172692f0c41b)


https://indico.cern.ch/event/1425820/timetable/

![image](https://github.com/user-attachments/assets/7f7c5f25-c4cc-4416-83fc-9b3172b23efc)


https://mattermost.web.cern.ch/alice/channels/o2-analysis-tutorial
