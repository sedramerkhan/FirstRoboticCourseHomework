# Section A _ Basic Linux Commands

__Q1. wroking current Directory__

```bash
pwd
```

__Q2. List all files in the current directory, including hidden files, with their permissions, sizes and ownership__



```bash
ls -la
```

__Q3. Directury Structure__
```text
robot_ws/
├── src/                  
│   ├── navigation/       
│   └── localization/     
├── config/             
└── logs/                
```

```bash
mkdir -p robot_ws/src/navigation/ robot_ws/src/localization/ robot_ws/config/ robot_ws/logs/

```


__Q4. Create files__


```bash
touch main.cpp config.yaml README.md
```

__Q5. copy robot_ws to backup__


```bash
cp -r robot_ws backup

```
-  -r copies directories recursively (including all subdirectories and files).

__Q6. Rename__

```bash
mv config.yaml robot_config.yaml
```


__Q7. last 20 lines of system.log__


1. journalctl -n 20

    Source: Reads directly from the system's compressed, binary journal database (/var/log/journal/).

2. tail -n 20 /var/log/syslog

    Source: Reads from a standard plain-text log file that a traditional logging daemon (rsyslog) generates by copying events out of the binary journal.


__Q8. Absolute path of python 3 excecutable__
```bash
which python3
```

```bash
type -p python3
```

__Q9. The Diffference between cd commands__
```bash
cd /
```
top-level root directory of the entire system.

```bash
cd ~
```
my personal user account home directory (/home/sedra).

```bash
cd ..
```
Moves up exactly one folder level to the parent directory of my current location.

```bash
cd -
```
back to the previous directory I was working in before the last change.


__Q10. manual and uage information of the chmod command__

```bash

chmod 777 filename

```

first seven is for owner second for group and third for others

Read: 4, Write: 2 , Execute: 1 => full access = 7


``` bash
chmod +x filename
```

give execute permission for owner, group and others




# Section B — Intermediate Linux commands



__Q11. All .cpp files__

```bash

find ~ -type f -name "*.cpp"

```

The find command automatically searches recursively by default.


__Q12. Search recursively for the word ERROR inside all .log files in a directory, ignoring case__

```bash

grep -ri "error" --include="*.log" .

```
-r (or -R): Searches recursively



__Q13. Count WARNING in robot.log__
```bash
grep -c "WARNING" robot.log

```
-c: Tells the command to count the matching lines instead of printing them out.


__Q14. > vs >> in echo__

operator > is for overwriting while >> for appending 

__Q15. Execute a command and save its standard output and standard error into two separate files.__
```bash 
python3 navigation.py
```
__Expected output files:
output.log and errors.log__

```bash
python3 navigation.py > output.log 2> errors.log

```

• 2> errors.log captured the missing file message.

• > output.log wiped the file clean and waited for output, but since the script never actually ran, it remained completely empty.

__Q18. Display the available disk space and the total size of the robot_ws directory in human-readable format.__

```bash
df -h .

```
• Without the dot (df -h): The terminal prints out a massive, confusing list of every single drive, partition, virtual drive, and temporary memory mount on your entire machine.

• With the dot (df -h .): It filters out all that extra noise and shows you a single line—the exact hard drive partition where your robot_ws folder lives, so you know exactly how much space you have left to use.

output: 
| Filesystem | Size | Used | Avail | Use% | Mounted on |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/dev/nvme0n1p6` | **196G** | 26G | **161G** | 14% | `/` |


__total size of robot_ws folder__

```bash
du -sh ~/Desktop/robot_ws
```

28K	/home/sedra/Desktop/robot_ws

__Q19. Compress the robot_ws directory into robot_backup.tar.gz, then write the command to extract it.__

```bash
tar -czvf robot_backup.tar.gz robot_ws
```

```bash
tar -xzvf robot_backup.tar.gz
```

• The archive file remains intact after extraction as a safety measure.

• To delete the backup file manually afterward, run rm robot_backup.tar.gz.



__Q20. Explain the purpose of each symbol and give an example.__

| Symbol | Purpose | Example |
| :--- | :--- | :--- |
| **`\|`** | Passes the output of the first command as the input to the second command. | `cat output.log \| grep "ERROR"` |
| **`&&`** | Runs the second command *only* if the first command completes successfully. | `cd robot_ws && ls` |
| **`\|\|`** | Runs the second command *only* if the first command fails. | `mkdir robot_ws \|\| echo "Failed"` |
| **`&`** | Runs a command in the background, freeing up the terminal instantly. | `python3 navigation.py &` |
| **`*`** | Wildcard that matches any sequence of characters in a filename. | `rm *.log` |
| **`$`** | Used to read or reference the value stored in a variable. | `echo $USER` |


# Section C — Advanced Linux commands

__Q21. Finding large files__

```bash
find /home -type f -size +500M 2> /dev/null
```

• -type f limits the search to regular files.

• -size +500M filters for files strictly larger than 500 Megabytes.

• 2> /dev/null silences and discards all permission-denied error messages.


__Q22. Advanced filtering__

```bash
printf "robot1,active,80\nrobot2,inactive,30\nrobot3,active,95\nrobot4,active,65\nrobot5,inactive,20\n" > robots.txt
```

```bash
awk -F',' '\$2 == "active" && \$3 > 70 {print \$1}' robots.txt
```

• `printf` writes the structured robotics lines with newlines (`\n`) directly into `robots.txt`.

• `-F','` instructs `awk` to treat the commas as field delimiters to accurately parse the columns.

• `\$2 == "active" && \$3 > 70` filters for entries matching the precise status and threshold metrics.

• `{print \$1}` prints out only the contents of the first column containing the targeted robot names.

__missing Q23 - Q24__


__Q25. Symbolic and Hard Links__

```bash
touch original.txt
ln original.txt hardlink.txt
ln -s original.txt symlink.txt
rm original.txt
```

hardlink.txt still works. Its contents remain intact and readable.

symlink.txt is broken (a dangling symlink). Trying to read it fails with No such file or directory.


__Q26. Network Troubleshooting__

Local IP Address

```bash
ip -4 addr show scope global
hostname -I
```
Network Interfaces and Link Status

```bash
ip link show
ip addr show
```




Remote Host Connectivity

```bash
ping -c 4 <remote_ip_or_hostname>
```

Routing Table

```bash
ip route show
```

Listening TCP and UDP Ports

```bash
ss -tulnp
```

`-t` TCP, 
`-u` UDP, 
`-l` listening,
`-n` numeric ports/addresses, 
`-p` show process using the socket.


__Q27. Find and delete__

Display Matching .log Files Older Than 7 Days in ~/robot_ws/logs.


```bash
find ~/robot_ws/logs -type f -name "*.log" -mtime +7 -ls
```

Delete Matching .log Files Older Than 7 Days in ~/robot_ws/logs

```bash
find ~/robot_ws/logs -type f -name "*.log" -mtime +7 -delete

```

__Q28. System Resources__

CPU Consumption per Process

```bash
ps aux --sort=-%cpu
```

RAM Consumption per Process

```bash
ps aux --sort=-%mem
```

Available Memory

```bash
free -h
```

GPU Utilization (NVIDIA)

```bash
nvidia-smi
```

Disk Usage

```bash
df -h
```

- To check directory sizes inside the workspace: du -sh ~/robot_ws/*.

Top Five Processes Consuming the Most Memory

```bash
ps aux --sort=-%mem | head -n 6
```

__Q29. Bash Scripting__

```bash
#!/usr/bin/env bash
set -euo pipefail

if [ -d "robot_ws" ]; then
    timestamp=$(date +"%Y%m%d_%H%M%S")
    archive_name="robot_ws_backup_${timestamp}.tar.gz"
    tar -czf "$archive_name" robot_ws
    echo "Backup created: $archive_name"
else
    echo "Error: Directory 'robot_ws' does not exist in $(pwd)." >&2
    exit 1
fi
```
Make it executable and run it:

```bash
chmod +x backup_robot_ws.sh
./backup_robot_ws.sh
```

__Q30. Command analysis__
```bash
ps aux | sort -nrk 3 | head -n 5

```
`ps aux`: Lists all running processes across all users (a), including processes without a controlling terminal (u), and processes not attached to a terminal (x). Column 3 in ps aux output is %CPU.

`|`: Sends the standard output of ps aux as the standard input to sort.

`sort -nrk 3`: Sorts lines using column 3 (-k 3) numerically (-n) in reverse/descending order (-r), putting the highest %CPU values at the top.

`|`: Passes the sorted output into head.

`head -n 5`: Outputs only the first 5 lines (-n 5) of the sorted stream.




# Section D — Linux permissions and ownership

__Q31. permissions in ls -l__

__-rwxr-x---__

__Owner: ahmed · Group: robotics · File: launch.sh__


__a.__ r = read, w = write, x = exceute

__b.__ member in robotic group can't modiy the file (no write permission)

__c.__ user outside the group can't excecute

__d__. 
rwx = 7
r-x = 5
--- = 0 


__Q32. Permissions Conversion Table__

| Numeric permission | Symbolic permission |
| :--- | :--- |
| **755** | rwxr-xr-x |
| **644** | rw-r--r-- |
| **700** | rwx------ |
| **640** | rw-r----- |
| 770 | `rwxrwx---` |
| 640 | `rw-r-----` |
| 555 | `r-xr-xr-x` |
| 600 | `rw-------` |


__Q33.  File Permissions Grid Matrix__

| Category | Read | Write | Execute |
| :--- | :--- | :--- | :--- |
| **Owner** | Yes | Yes | Yes |
| **Group** | Yes | No | Yes |
| **Others** | Yes | No | No |


```bash
chmod 764 controller.py

```

```bash
chmod u=rwx,g=rx,o=rx controller.py

```

__Q34. Modifying existing permissions symbolically__

__A file currently has permission 644.__


Adding execute permission to the owner:
```bash
chmod u+x filename
```

Removing read permission from others:
```bash
chmod o-r filename
```

Adding write permission to the group:
```bash
chmod g+w filename
```

Final numerical permission: 700



__Q35. Ownership and Groups__

drwxr-x--- root root robot_ws 

You have a user called developer and a group called robotics.


a. Change the owner to developer.
```bash
chown developer robot_ws
```

b. Change the group to robotics.

```bash
chgrp robotics robot_ws
```

c. Apply ownership changes recursively.

```bash
chown -R developer:robotics robot_ws
```

Using owner:group updates both user and group ownership in one command

d. Add developer to the robotics group without removing existing group memberships.

```bash
sudo usermod -aG robotics developer
```

e. Verify that the user belongs to the group.

```bash

id developer
groups developer

```

__Q36. Directory permissions__
user with read permission can not do `cd` becuase user needs excecute permission (it moves your shell's current working directory into it)

read: could list names of files and folders

write: create, rename ... folder/file

excecute: can traverse folder and run files ...


__Q37. Recursive permission challenge__

this from robot_ws directory:
All Directory: 755
non-script: 644
shell: 755

```bash

find . -type d -exec chmod 755 {} +
find . -type f ! -name "*.sh" -exec chmod 644 {} +
find . -type f -name "*.sh" -exec chmod 755 {} +

```

__Q38. umask__

umask (user file-creation mode mask) is a shell/kernel mask that removes (clears) permission bits from the default mode requested when a new file or directory is created.

```bash

umask 027
touch test.txt
mkdir test_dir

```


permsion of `test.txt`: 640

defualt permission for files is 666 
so with umask 027 it will be:
owner: 6-0 = 6
group: 6-2 = 4
others: 6-7 = 0

Permission of `test_dir`: 750

defualt permission for directories is 777
so with umask 027 it will be:
owner: 7-0 = 7
group: 7-2 = 5
others: 7-7 = 0


Linux uses different default base modes for files (666) and directories (777)



Umansk for default permissions so only the Owner has access: 077

To make this permanent for your shell user, add umask 077 to your shell startup file (such as ~/.bashrc or ~/.profile):

```bash

echo "umask 077" >> ~/.bashrc
```

__Q39. Special permissions__

Those numbers are special permission bits that sit above the standard rwx (4, 2, 1) bits:

__4000 (SUID)__

Runs an executable using the file owner's privileges instead of the caller's privileges. Example: 4755 (-rwsr-xr-x) gives rwxr-xr-x plus SUID.

__2000 (SGID)__

 On a directory, forces newly created files/folders inside to inherit the directory's group (2775 -> drwxrwsr-x). On an executable, runs with the file group's privileges.

___1000 (Sticky bit)__

 On a shared directory (1777 -> drwxrwxrwt), stops users from deleting or renaming files owned by someone else.

__Lowercase s vs. Uppercase S__

___Lowercase s___: Both the special bit (u+s or g+s) and the execute bit (x) are on (for example, 4755 has 7 = rwx for owner, so it shows rws).

___Uppercase S___: The special bit is on, but execute (x) is off (for example, chmod 4644 file gives -rwS-r--r--).


___Why /tmp Normally Has the Sticky Bit Enabled___

`/tmp` is a shared scratch space where all users need write/execute access (1777 / drwxrwxrwt) to create temporary files. Without the sticky bit, any user with write access to /tmp could delete or rename temporary files belonging to other users, potentially breaking running programs or causing data loss. The sticky bit ensures users can still create their own files in /tmp while protecting everyone else's files from being deleted by others.

__Q40. Shared engineering workspace__
__ou are managing a robotics engineering team.
There are three users:
ahmed, omar, sara
Create a shared directory:
`/opt/robot_project`__

__1. all group and users exist__

```bash

sudo groupadd -f robotics
for user in ahmed omar sara; do
    id "$user" &>/dev/null || sudo useradd -m -G robotics "$user"
    sudo usermod -aG robotics "$user"
done
```

__Create /opt/robot_project, Set Ownership, and Enable SGID__

```bash

sudo mkdir -p /opt/robot_project
sudo chown root:robotics /opt/robot_project
sudo chmod 2770 /opt/robot_project

```

__Set Default ACLs (Access Control List)for Newly Created Files and Subdirectories__
```bash
sudo setfacl -d -m u::rwx,g::rwx,o::--- /opt/robot_project
sudo setfacl -d -m m::rwx /opt/robot_project
```

__Verify Permissions and Default ACLs__

```bash

ls -ld /opt/robot_project
getfacl /opt/robot_project
```



# Section E — Git and real-world troubleshooting



__Q41. Git fundamentals__

* **Working directory:** The local directory on your computer where you are actively modifying, creating, and editing your code files.
  *  `git status` shows untracked or modified files here.

* **Staging area:** A dynamic index file where you pick and prep changes that you want to include in your next commit snapshot.
  * `git add` moves your modified files from the working directory into this area.

* **Local repository:** The hidden `.git` directory on your drive containing your complete history of saved snapshots (commits) and branches.
  * `git commit` permanently saves your staged changes here.

* **Remote repository:** A hosted server version (like GitHub, GitLab, or Bitbucket) that stores your shared project history online.
  * `git push` uploads your local commits to this server.

**Commands required to transfer changes from the working directory to the remote repository:**

```bash
git add .
```

```bash
git commit -m "Initial Commit"
```

```bash
git push origin main
```
__Q42. Commands to create repo__

```bash

echo "# FirstRoboticCourseHomework" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/sedramerkhan/FirstRoboticCourseHomework.git
git push -u origin main
```

this will ask for email and password (generate classic token from github setting)

for credintial caching:
```bash
git config --global credential.helper store
```
then after next time push no need to enter the username and password again


__Q43.Branch management__

```bash
git checkout -b feature/localization
git add .
git commit -m "feat: add localization support"
git push -u origin feature/localization


git checkout main
git merge feature/localization
git push origin main
git branch -d feature/localization
```

__Q44. Git merge conflicts__

this represent conflict in max_spead line 
`HEAD` is the local changes , to fix this open the file and type 1.5 in you hands and remove the <<<>>>
then do `git add . / filename` and commit 

to abort (cancel and undo the in progress merge) then:
```bash
git merge --abort
```

__Q45.__


__Q46. Git Stash__

run command to stash changes:
```bash
git stash push -u -m "wip: unfinished slam changes"
```

switch to main and do the fix and push then reswitch to feature bransh and pop / apply the stash

pop: remove the stash completely
apply: keep the stash and apply it to project




__Q47. Rebase vs Merge__

git merge creates a new merge commit that ties two branch histories together while keeping all existing commits unchanged. git rebase copies your branch's commits onto a new base commit, generating new commit hashes and altering history.


since rebase create new commit hashes this may cuase conflict with teammate files and needs him to resolve old conflicts again

__Q48. GitHub authentication and permissions__

denied means user do not have the authority to push commits

he is authonticated to see the repo without permission maybe to modiy it 
and that's the diffrence between authentication and authorization 
authorization means to give the user what he able to do


c. to verify the Configured remote url:

```bash
git remote -v
```

d. GitHub deprecated account password authentication for Git operations over HTTPS; you must use a Personal Access Token (PAT) (or an SSH key) instead.


E. Generate a classic PAT in GitHub (Settings → Developer settings → Personal access tokens).

Cache credentials locally so you do not re-enter them each time 
```bash
git config --global credential.helper store #Linux/macOS  
git config --global credential.helper manager  #Windows

```

On your next git push, enter your GitHub username and paste the PAT when prompted for the password.

SSH Key:

Generate a key pair locally:

```Bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```
Copy the public key (cat ~/.ssh/id_ed25519.pub) and add it under GitHub → Settings → SSH and GPG keys.

Point the remote to the SSH URL:

```Bash
git remote set-url origin git@github.com:<owner>/<repo>.git
```

F. Auth verifiy who you are while Authoriztion determine what you can do

G. sudo is thing relted to system isself (OS) not your access on git so the answer is No 


__Q49. Recovering lost commits__

find the coomit hash using
```bash
git reflog
```
then reset current branch to it

```
git reset --hard hash
```
cherry-pick could be used for returning one lost commit

git connot recover uncommited changes discarded with reset command since they are not commited or stashed


`git log`: return the undeleted commits

`git reflog`: return deleted too

