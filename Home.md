# Welcome to the List-of-useful-Linux-commands wiki!
#In alphabetical order


**alias** without arguments lists current replacements. alias original='new string'. Makes frequent long commands easier.


**alien** converts between .rpm and .deb packages to share programs between red hat and debian ubunto. alien -r provides the other way conversion


**adduser sbdy** it will create sbdy as new user

 
**apt-get install remove autoremove purge** installs a package, or removes with dependencies but conf files need purging

**apropos** shows the entrances of man for the key term passed as argument to apropos command


**cat** provides to the output the contents of a file. Related to **tac**


**cal** prints an ASCII calendar of the current month if no arguments are provided.


**cron** ejeccuta de forma períodica  líneas del archivo crontab. Especifica codificado períodos o fechas y hace correr una ruta usuario línea de script


**dpkg** dpkg -S shows to which package a file belongs autoremove or purge may follow. It shows conf files too.


**du** disk usage. Shows which directories or files take the disk space. It can be piped to sort by size. 

**echo** returns what whe pass to the standard output. Useful to emit messages across the execution of bash script or, most importantly, to get the content of enviroment variables, like echo $HOME or echo $JAVA_HOME

**env** shows environment variables. It can be a lengthy list, consider env | grep 'MY_DESIRED_VARIABLE_OR_PART'


** find** Find files -type f or directories -type f, recursively from current location. Specify search start point as appropriate as find / -iname '*.mp3'. Option -iname looks for name as specified. -ctime 7 searches for 7 days before. 
**finger** provides  information  on all users or a specific user if passed as parameter. Useful as finger -s or finger -l user. finger -p hides information in .plan .project and .pgp


**free** shows how much memore there is left. See top and htop. 


**groupadd mice** it will add a new group called **mice**  


**last** shows a history of the users that have logged in, including system time when they logged in and out

**ldd** path to a program shows the dependencies and shared libraries


**locate** looks for a file in an indexed database. Search is fast but it may require an updatedb command to avoid missing recent changes. It is automatically wildcard powered, so locate LogBook will retrieve LoogBook.txt and LogBook.html locate PAROFFILEDIRECTORYNAME | xargs grep 'DESIREDCONTENT' will find if a string is in any file meeting the locate criteria. First part of pipe will accept find results too. 


**ls** it will list files and directories at the current directory, but usually better to format the output as ls -alt or pipe it into **more** to get long output in page batches. Usage as ls -alth much convenient, especially the -h switch enables to show the 'human readable' (K,M,Gb) size of files. 

**lscpu** shows the architecture of processors in our machine /virtual machine. Useful to set parameters about number of threads to run a demanding command like bwa mem -t


**mail** simple form to send emails from command line

**mount** lists all mounted devices, useful to access USB memories
**mutt** a more elaborate form to send email from command line
**passwd** it may check or change our own password or other users. passwd -S user checks the user's paassed; passwd -Sa displays status for all accounts. 

**ping** used in conjunction with a domain name, it sends a standard test message to check if the site is alive and, if so, how long it takes return communication.
  
**ps -aux** Lists active processes in a readable way, some kind of list **ps-auxf** is kind of a tree. The number of process shown is useful to be used with **kill** to stop a process. 

**pwd** print working directory. Knowing where we are

**rm -rfv** removes recursively, in a forced way (no asking first) and provides verbose explanation


**rmdir --ignore-fail-on-non-empty** removes directories even if not empty


**scp** copies files between machines. See ssh. 


**sed** standard editor of text files from command line. Works with regexp.

 
**sftp** protocol to transfer files between machines. See ssh


**ssh** it  means secure  shell, access gate to remote execution of commands. See scp, sftp. Session ends by exit, logout or ctrl+d


**tac** provides the contents of a file in reverse order
**top** lists active processes by top priority, showing memory and cpu usage. 


**userdel nobdy** it will delete user nobdy  
**usermod** it may change a user profile in various ways,as for example in order to set an expiry date of the account or cause it to get locked, change the account name.......
**whatis** provides a one line description of a command

**whereis** looks for binaries and man pages. Output some more extensive than which

**which** easy way to look for programs (binaries). Related to whereis

**who** shows who is logged into the system  

**wget** more powerful downloader. Supports http;https;ftp. Big advantage over downloading from a web page and right clicking the link is that using wget and pasting the url to the file at a point of the directory tree we already have the downloaded file in the location that we prefer






