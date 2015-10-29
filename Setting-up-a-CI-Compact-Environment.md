# CI Compact Environment
##Run scripts on local environment
The following steps describe the process for running the build scripts locally on the CI Compact environment.

1.	Log on to the new environment as root.
2.	Install Git
`yum install git`
3.	Clone the NEUS repository from GitHub
`git clone http://github.com/iturner/neus /neus`
4.	Run the pre-deploy installation script (installs Ansible etc.):
`cd /neus/scripts`
`sh ./pre-deploy.sh`
5.	Run the fetch script to cache build files (this will take a while):
`cd /neus`
`sh ./fetch.sh`
6.	Run ssh to connect to the new environment so that its key is stored, once stored, log off:
`ssh root@<local-ip-address>`
(enter password when prompted)
(enter y to store key)
`exit`
7.	Edit the following files:
a.	book-ci-compact.yml – comment out roles that are not required (insert # at start of the line)
b.	ci-compact-inventory.txt – change the IP address to that of the new environment.
8.	Run the build script:
`cd /neus/plays`
`ansible-playbook book-ci-compact.yml –i ci-compact-inventory.txt –u root –k`
(enter password when prompted)
9.	Wait for scripts to complete, and then carry out instructions in the CI Compact Environment Initial Setup document.
