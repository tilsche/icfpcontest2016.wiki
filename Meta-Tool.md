##ICFPC Meta Tool##

###This year's ICFPC problem is the NP-hard problem of sorting lists, but you are looking for a challenge ;)###

After initializing your Python3 icfpc meta tool with `./init.py`, you add all the given tasks of unsorted lists with
```
./add.py task example/tasks/1.txt example/tasks/2.txt example/tasks/3.txt
```

The first idea you come up with is just shuffling the unsorted arrays once. After coding, you add it:
```
./add.py version example/versions/shuffle.py
```

You have a good feeling, now you wanna know how your solution does on all tasks:
```
./run.py quick example/versions/shuffle.py
```

But wait: how would this tool know how to parse the output of your program and rate your sorted array? You have to provide two files: `cp example/evaluate.py .` and `cp example/execute.py .` Evaluate just measures the distance of your solution to the sorted array. Now you are ready to go:
```
./run.py quick example/versions/shuffle.py
```

Your solution is executed in parallel on all tasks you added! You get a nice output of something like this:
```
task:	example/tasks/1.txt
score:	-474

task:	example/tasks/2.txt
score:	-142

task:	example/tasks/3.txt
score:	-54
```

You are a bit disappointed as the top score would be 0.0. But you decide to give it another go: Why shuffle the array one time, when you can [shuffle until it is sorted](https://en.wikipedia.org/wiki/Bogosort)?
```
./add.py version example/versions/expensive.py
```

You run it: `./run.py quick example/versions/expensive.py`, but now you have to wait 2 minutes. Somehow your program takes forever, maybe the array is too large? After 2 minutes, your program is cancelled and you get an output like this:
```
task:	example/tasks/1.txt
score:	-577

task:	example/tasks/2.txt
score:	0

task:	example/tasks/3.txt
score:	0
```

Nice! You solved two tasks correctly! Let's compare our two programs(you need to `pip install tabulate` or `pip3 install tabulate`):
```
./report.py
```
```
In each row, you can see one of your versions, in each column you see how it did on some task over multiple runs
Format is
	Minimum Score / Average Score / Maximum Score
over all runs of this Version\Task combination.
╒═══════════════════════════════╤═══════════════════════╤═══════════════════════╤═══════════════════════╕
│ Vers\Task                     │ example/tasks/1.txt   │ example/tasks/2.txt   │ example/tasks/3.txt   │
╞═══════════════════════════════╪═══════════════════════╪═══════════════════════╪═══════════════════════╡
│ example/versions/shuffle.py   │ -474.0/-474.0/-474.0  │ -142.0/-142.0/-142.0  │ -54.0/-54.0/-54.0     │
├───────────────────────────────┼───────────────────────┼───────────────────────┼───────────────────────┤
│ example/versions/expensive.py │ -577.0/-577.0/-577.0  │ 0.0/0.0/0.0           │ 0.0/0.0/0.0           │
╘═══════════════════════════════╧═══════════════════════╧═══════════════════════╧═══════════════════════╛
```

You decide to let your first program run a bit more to get a better solution on the first task(`./run.py quick example/versions/shuffle.py`), after this you get a nice improvement of:
```
╒═══════════════════════════════╤═══════════════════════════════════╤═══════════════════════╤═══════════════════════╕
│ Vers\Task                     │ example/tasks/1.txt               │ example/tasks/2.txt   │ example/tasks/3.txt   │
╞═══════════════════════════════╪═══════════════════════════════════╪═══════════════════════╪═══════════════════════╡
│ example/versions/shuffle.py   │ -546.0/-411.73333333333335/-266.0 │ -160.0/-132.0/-60.0   │ -64.0/-46.8/-18.0     │
├───────────────────────────────┼───────────────────────────────────┼───────────────────────┼───────────────────────┤
│ example/versions/expensive.py │ -577.0/-577.0/-577.0              │ 0.0/0.0/0.0           │ 0.0/0.0/0.0           │
╘═══════════════════════════════╧═══════════════════════════════════╧═══════════════════════╧═══════════════════════╛
```

After googling, you found some shady guy on Stackoverflow proclaiming there was a solution in `O(n log n)` and it is a built-in of python. Ready to rip his post apart, you implement his solution, just to be sure:
```
./add.py version example/versions/sort.py
```

After running it with `./run.py quick example/versions/sort.py`, lo and behold! You just solved the task perfectly:
```
task:	example/tasks/1.txt
score:	0

task:	example/tasks/2.txt
score:	0

task:	example/tasks/3.txt
score:	0
```

After upvoting the shady guy's post, you decide to submit your perfect score to ICFPC via
```
./submit best all
```
but nobody implemented that command yet, you fail the lightning division and decide to spend the rest of the contest looking at cat pictures:

![Derp](http://bestscreenwallpaper.pro/wp-content/uploads/2014/11/Cat-Picture-Crazy-Cat-Cats-12.jpg)

###Things to do to make this thing usable before the contest:###

1. ~~Intelligent parallelization: If we have 24 cores, we wanna run 24 or 23 tasks in parallel, no more no less. Currently as many processes are created as there are tasks.~~ [1dca9d43a969](https://github.com/tilsche/icfpcontest2016/commit/1dca9d43a9696de026e437e11fd5eb07769b1400) only starts as many processes as there are cores.
2. Further: What happens if our program versions use multiple cores? Then we either have to limit the programs to 24/tasks cores, or our scheduler to 24/n tasks. Or we trust our own programs ;)
3. We want this to run 24/7 to always improve scores. Something like "./run.py explore" This would run every version on every task non-stop. Maybe prefer versions and tasks with fewer results. Even better: Monte Carlo Tree Search over all versions: find a balance of exploring promising versions and still making sure every version has some coverage.
4. Problem with this: how to make sure `./run.py quick someversion.exe` gets executed immediately to get fast feedback while still running as many versions as possible in background. Either wait for all current runs to be finished, but this delays `quick` runs. Or cancel all current runs and only run those for the `quick` task. But then two guys want to execute `quick`, they cancel each other. We either need priorities or introduce some Queue (in DB?)

###Nice to have:###

0. Pathing: currently you can store the same file twice: `./something.txt` and `something.txt`. Nothing makes the paths canonical.
1. Currently "./add.py" just saves a path, if you overwrite the program, the stats become worthless, you have to copy your shit manually to fix some version. Maybe some automatic copying would be cool.
2. git pulling of new versions / tags via command, or even automatic
3. Passing of parameters to our program versions: cores, time, rand seeds, ...
4. Make it distributed. Not just one machine but several crunching in parallel, while still committing to the same DB.
5. Maybe get rid of individual scripts and just include them, then you can do "./icfp.py run quick someversion.exe"
6. Better reporting. As of now, you can only `sqlite3 .icpfc/db.db` if you want something special
7. Somebody who knows Python should look into this shit to make sure it does not break...
8. Web interface with shiny graphs :)


I am short on time this weekend, so feel free to create issues for the important tasks or comment/implement!