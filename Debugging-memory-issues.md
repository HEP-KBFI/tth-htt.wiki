#### Table of contents

* [htop](#htop)
* [time](#time)
* [prmon](#prmon)
* [Valgrind](#valgrind)
    * [massif](#massif)
    * [memcheck](#memcheck)
    * [callgrind](#callgrind)
* [igprof](#igprof)

This section gives a brief overview of the tools that help to recognize and identify any problems that are caused by excessive memory usage.

The memory footprint can come in many flavors, the most notable of which are the VSIZE (or virtual size) and RSS (or resident set size) memory. In simple terms, one can think of the RSS memory that is "intrinsic" to a given process while VSIZE memory includes additional overhead cost associated with loading all shared libraries and binaries that the program is linked against. In a way, VSIZE overestimates the "true" memory usage while the RSS memory gives a more realistic estimate of the memory footprint. For this reason, many cluster and grid schedulers are configured to monitor the RSS memory of a program, and instantly kill the process if its RSS memory consumption exceeds a certain threshold. The default limit in most schedulers (such as SLURM or grid) is 2GB.

### htop

Simply calling [`htop`](https://linux.die.net/man/1/htop) will bring the user to a table that lists the running processes and threads in the host machine. The table dedicates one row per process (or per thread if the program is multi-threaded) while each column gives more the details about the process (or thread):
- PID or process ID, that is unique ID to a given process;
- PRI or priority, equal to niceness + 20;
- NI or niceness, a number between -20 and +20 (default 0) \*;
- VIRT or virtual size memory;
- RES or RSS memory;
- SHR or shared memory;
- S or status of the process;
- CPU%;
- MEM%;
- TIME+ wall time;
- Command (modulo inlined environment variables, redirections and pipes).

`htop` is great for identifying problems in the host machine (especially if someone's misuing it) but not so great when debugging a single program:
- the update interval can be too short to miss the actual peak memory usage;
- the user has to search for the program that they are interested in, and might never be able to find it if the process is short-lived.

![](https://raw.githubusercontent.com/wiki/HEP-KBFI/tth-htt/figures/debug_htop.png)

\* Niceness basically tells how agressively the process is configured to consume the CPU and memory resources of the host machine. You can overwrite this setting with the [`renice`](https://man7.org/linux/man-pages/man1/renice.1.html) command.

### time

A better alternative to `htop` for finding peak memory usage is:
```bash
/usr/bin/time --verbose [your command with arguments]
```
After the program finishes, `time` will list key bencmarks of the process, including the peak RSS memory usage. This program great for recognizing that there's a memory hog somewhere in your program, but it doesn't tell much about the nature of it, eg it doesn't tell if the memory usage gradually increases over time or if there's a sudden peak.

![](https://raw.githubusercontent.com/wiki/HEP-KBFI/tth-htt/figures/debug_time.png)

### prmon

In order to understand the memory profile a little bit better, one can use [`prmon`](https://github.com/HSF/prmon):
```bash
/home/software/bin/prmon -i 1 -- [your command with arguments]
```
The above command records the memory usage once per second (`-i 1`) and saves them to `prmon.txt` and `prmon.json` files (can be reconfigured with `-f` and `-j` options, respectively) after the program terminates. Unlike the `time` command, it's also possible to attach `prmon` to an already running program (that you yourself started) via `-p` option.

The log file can be turned into a plot detailing the VSIZE, PSS, RSS memory and swap consumption in units of GB over running time of the program with the following command:
```bash
/home/software/bin/prmon_plot.py --input prmon.txt --xvar wtime --yvar vmem,pss,rss,swap --yunit GB
```

![](https://raw.githubusercontent.com/wiki/HEP-KBFI/tth-htt/figures/debug_prmon.png)

### Valgrind

#### massif

#### memcheck

#### callgrind

### igprof
