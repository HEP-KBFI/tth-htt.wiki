For all possible options visit [SLURM documentation](https://slurm.schedmd.com/squeue.html).

**Check how many jobs are currently in the queue**
```
squeue -h | wc -l
```

**Check how many jobs have *you* submitted to the queue**
```
squeue -u $USER -h | wc -l
```

**Check how many jobs are currently in the running state**
```
squeue -h -t r | wc -l
```

**Check how many jobs are currently in the pending state**
```
squeue -h -t pd | wc -l
```

**Check how many jobs each user has submitted to the queue**
```
squeue -h -o "%u" | sort | uniq -c | sort -nr -k2
```

**Display the actual command, runtime, node and user who submitted of jobs to the queue**
```
squeue -h -o "%o %A %M %u"
```