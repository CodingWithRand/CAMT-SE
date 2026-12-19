# Basic Devop Lab (953234)
TL;DR Hope prof. won't remove these lab sheets, ever.
## Lab1
Git... With Git Fork. New tool.
[Lab Instruction](https://docs.google.com/document/d/17RNpwKaZmv6DtHz24NSH5honnWRiwW-kxLJDtzkKAco/edit?tab=t.0)
## Lab2
This is a whole bunch of mess. Remote repo...
[Lab Instruction](https://docs.google.com/document/d/1kvYl8xF-5lNzHA8KwSfZsAiHv2Lz42O6f953EORnA04/edit?tab=t.0)
## Lab3
Okay, I should've completed ts before lab time. Today, we do a somewhat proper git workflow. Like how/where should we commit the code to, which branch? Should I create new branch? Then, do rebase, and open issues.
[Lab Instruction](https://docs.google.com/document/d/1Vt0Emeqv2lguNH9wdWDltKasVE2plhKZxvU9YvD3sVA/edit?tab=t.0)
## Lab4
First half is about issue template, pull request, project management tool on github. Just wow, i don't need trello ig.

Another half is linux. Cool, you can install ubuntu environment on window.
[Lab Instruction](https://docs.google.com/document/d/1iu-WGs0SSw8itlHC7tFtHeAeX7rwREdEtW1qdbAVni8/edit?tab=t.0)
## Lab5
AWS VM EC2 Setup. Please read the lab sheet carefully and do external research [Lab Instruction](https://docs.google.com/document/d/1BvHuzQz8Kj_dZBb_jLZV_ZgYV1MRJu7a2yQ8Vmuxh5c/edit?tab=t.0)

### Additional Note
1. Upload file from Window to Linux with `scp`
```bash
# scp -i "<absolute-path>/pair_key.pem" <file-path> <ec2-user (ubuntu in this lab>@<public-dns>:/var/www/html
scp -i "C:\Programming Projects\GitHub Repositories\CAMT-SE\lab_key.pem" ./outrowhitethene.html ubuntu@ec2-100-53-124-187.compute-1.amazonaws.com:/var/www/html
```
`public-dns` change every time you start a new instance
2. You can access the site through `Auto-assigned IP address (Public IP)` in the instance info.
3. On Window, make sure you remove everyone else's permission to the `*.pem` file and only keep yourself read-only permission. (Right click on the file > Properties > Security Tab > Advanced > Disable inheritance > Add > Select Principal > Type your username of your window > OK > Apply) Now, you won't get something like tis again.
```shell
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
# or
ec2-user@ec2-100-53-124-187.compute-1.amazonaws.com: Permission denied (publickey).
C:\WINDOWS\System32\OpenSSH\scp.exe: Connection closed
```