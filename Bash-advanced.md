## :memo:Bash advanced
### When problem entring a folder your own
`chmod -R 755 foldername`

### Add members to a Group
`usermod -aG group user`

### Kill process based on process name pattern
`pkill -f testraw`

### Check group members
`cat /etc/group`

### Make folders recursively owned by a user and a group
```
sudo chown -R user:group *
sudo chmod g+w -R node_modules
```

### Show command using PID
`ps -o cmd fp PID |less -+S`

### Check the PID of last executed command
`echo $!`

### Check memory usage by a user in GB
`ps hax -o rss,user | grep user |awk 'BEGIN {FS = " "} ; {sum+=$1} END {print sum/1000000}'`

### Check memory usage by all users in GB
`ps hax -o rss,user | awk 'BEGIN {FS = " "} ; {sum+=$1} END {print sum/1000000}'`

### Ipssmonstera IP address and map drive
```
130.92.155.10
sudo mount -t cifs -o username=choudhury //130.92.155.10/EcoGen /media/EcoGen
```

### Clear buffer/cache memory
`echo 3 | sudo tee /proc/sys/vm/drop_caches`

### Restart p910 display
`sudo systemctl restart display-manager.service`


### Change timestamp:
`find . -exec touch {} \;`



### Find files
`find / -name '*libfontconfig1*'`
Or use locate  

### Find .gz files containing a pattern
`find . -name \*.gz  | $HOME/parallel-20190722/usr/local/bin/parallel -q zgrep -H -e "A00574:80:H7TYWDRXX:2:2101:1108:1000"`  
Or in slurm
```
sbatch -J find3 -c 20 --wrap "find . -name \*.gz  | $HOME/parallel-20190722/usr/local/bin/parallel -q zgrep -H -e "A00574:80:H7TYWDRXX:2:2101:1108:1000""
```

### Copy files
use screen, execute command and then Ctrl a+d to detatch
```
screen -rd #to reattach
rsync -avz --stats --safe-links C201SC18110128/C101HW18110129_TR/raw_data/W22* rchoudhury@binfservms01.unibe.ch:/data/users/rchoudhury/.
```

### md5sum
```
$ md5sum file1.fastq.gz # before
$ md5sum -c checksums.md5 # after
md5sum: WARNING: 1 of 3 computed checksums did NOT match
```
### Start jupyter notebook with cluster computer
READ: https://www2.vrdc.cornell.edu/news/ecco/step-4-using-ecco/running-a-jupyter-notebook-ipython-kernel-on-a-compute-node/  
https://jupyter-notebook.readthedocs.io/en/latest/public_server.html
```
conda create -n withjupyter python=3
conda activate withjupyter
jupyter notebook --generate-config
jupyter notebook password

ssh -L 8000:localhost:8888 rchoudhury@binfservms01.unibe.ch
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout mykey.key -out mycert.pem
conda install ipyparallel
ipcluster nbextension enable --user
```

### In slurm, set alias for useful sinfo, squeue and srun commands
```
alias si="sinfo --Node --format \"%N %P %g %C %O %T %E %H %m %e %d %l\""
alias sq="squeue --format \"%.18i %.9P %.8j %.8u %.2t %.10M %C %m %L %.6D %Q %R\""
alias sr="srun --pty /bin/bash"
```

### Slurm: When will my job execute?  
`scontrol show job jobid`  
look at approximate StartTime
 