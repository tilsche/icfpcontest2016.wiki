### TLDR

* Top-down solver that folds along edges given in the skeleton.
* Iterative deepening DFS brute force
* BFS sorted by resemblence
* C++, CGAL, Gnuplot, Python
* Frustrating task for non geometry insiders
* Lots of fun anyway

### Preamble

We were quite hyped for this year's contest, but actually at first we were quite frustrated that the announcement of the contest dates was only done via twitter, while the official website continued to promise that "details will be announced in due time". We only noticed after someone on /r/icfpcontest posted the twitter it out. Seriously, announcing the dates exclusively on twitter is just a bewilderingly stupid way to make sure no one gets the memo. For some people, scheduling a free 3-day-weekend in summer is already incredibly difficult. _Please_, dear future contest organizers, put the date announcement on the official page **ASAP**.

Anyway, we managed to recruit a total of 9 talented minds. We were also eager to prepare for the contest. Last year we lost all of our points because I submitted new solutions with minor syntax errors 10 minutes before the deadline, and the submission system used the last results. So we conceived this meta-system that handles tasks, levels and allows distributed workers to work on those without knowing whether we actually could use it.

With the last few hints, I actually presumed the task could be related to imperfect information games (check/fold -> Poker). I couldn't have been more wrong. The first thought that came to me when reading the actual task was _"Oh shit... how are we ever going to solve that?"_

# Day 1

So we convened around T+8 - reading the spec and trying to figure out what information out there could be useful and of course started to fold little square pieces of paper, which fortunately were stocked up in our office.

We basically agreed on C++ for the solver. At first we figured that using the GNU Multiple Precision Arithmetic Library would be good and started putting together geometry primitives together. Then we found CGAL and it sounded super mega awesome. So we quickly adapted it. I think we can all agree that computational geometry is not the most enjoyable thing to do. The prospect of it being taken care of by a library was very pleasant. In fact it took care of many primitives like polygons, (counter)-clockwise detection, transformation chaining, joining & intersection. But CGAL was also almost as much a pain to use as writing geometry manually. The compilation times skyrocketed, we should have spent some of the time waiting for the compiler to set up precompiled headers. Also let's say the CGAL documentation could be improved. How to compute the square root of a CGA::Gmpq? No it's not documented on Gmpq page (there is no such relevant member), there is also no sqrt function or the like. The free function CGAL::is_square does just what we needed, but how are you supposed to find it. But I'm jumping ahead...

We popped together the primitives for problems & solutions and by the end of day 1 we could shift a unit square to another unit square given by a problem. We also got a crude visualization using gnuplot, it actually served us quite well, except for the guy with the mac. But we were nowhere near a real solver. In our discussion we couldn't really figure out whether to search starting at the unit square and folding (top-down) towards the silhouette or the other way around (bottom-up). Apparently, starting from the silhouette won't find anything but perfect solutions, while it seemed better at utilizing the skeleton. So we kind of started at both ends using two sub-teams. On the top-down approach initially we were lacking a good way to represent the origami during the fold. I was stuck in my mind with using a silhouette-type date (Polygon_with_holes) which is kind of impossible to fold. It wasn't until I got some fresh air while biking home after the first day when It dawned me that the solution structure (facets & source / destination positions) is much easier to fold. We also didn't have a way yet to create problems at the end of day 1, so we used the easiest fold we could think of and submitted a couple of shifted versions of it as problems to not waste all points.

## Look here, my beautiful crane (resemblance 0.108591):

<img src="https://raw.githubusercontent.com/tilsche/icfpcontest2016/post-mortem/figures/00101.txt_simple.png_target.png" width="400px">


# Day 2

On day 2 we actually got started implementing the actual folding. The main problem was getting the transformation for mirroring, seems we were struck by [a nasty CGAL bug](https://github.com/CGAL/cgal/issues/1216). After lot's of digging, and checking with wolfram alpha, we found this magic code somewhere deep inside the darkest corners of CGAL that can actually do reflection but we had to copy-paste it:

    const auto& a = l.a();
    const auto& b = l.b();
    const auto& c = l.c();
    auto de = a * a + b * b;
    auto aa = b * b - a * a;
    auto bb = a * a - b * b;
    auto ab = a * b * -2;
    auto ac = a * c * -2;
    auto bc = b * c * -2;
    return transformation(aa, ab, ac, ab, bb, bc, de);

This is the kind of just-sacrifice-this-one-black-goat type of stuff that makes geometry horrifying for outsiders. Seriously, -2 as a magic constant?! But it actually worked. So we started to write a quick random-fold tool to generate problems.

### The dreaded task 98 ("windmill")

<img src="https://github.com/tilsche/icfpcontest2016/raw/master/tasks/pictures/98.txt.png" width="400px">


Before going on we took a quick look around the problems and found task 98. Having zero collective experience with origami and no notion of squash folds we actually sat there not being able to figure out how this is even possible. So we found this [amazing video](https://www.youtube.com/watch?v=v1r8eQJsrGg) and wasted some more time thinking on how to implement such a transition in multiple steps before giving up.

By the end of day 2 we had a very simple brute force solver that moves the unit square to one of the vertices of the silhouette and then does a fixed number of folds along the lines inside the skeleton. Using the skeleton lines for folding might be clever, but I suspect this is not sufficient in all cases. We also had a really cool dashboard on the projector showing the current leaderboard and some info about our solutions. Unfortunately there were neither useful solutions nor was the submission system ready yet. So the best part of the dashboard was the /r/pandagif tile.

### Hamsters, dashboard & pandas

<img src="https://raw.githubusercontent.com/tilsche/icfpcontest2016/post-mortem/figures/zebra-infused-hamster-gathering.jpg" width="500px">

# Day 3

On day 3 we implemented folding a vertex along a given line (instead of the whole intermediate origami).
This uses a graph in which edges are the vertices and facets are nodes. A flood-fill along all vertices that are on one side of the graph - starting with the ones from the facet to be folded, gives all facets that are affected by the fold. We figured out that this generalized fold can even handle the dreaded squash/windmill fold by folding through paper - a constraint neither the spec nor our code would care about. Having a working test that folds 1/4 part of a windmill was a huge achievement for us geometry ignoramuses. Although it felt like this should have been something to be done by the end of the day - last year we were able to spend much more time on the actual solvers and optimization rather than the primitives. There was even one important primitive missing: rotating the origami onto a line segment. It was quite clear that this wasn't generally possible, so we had to channel all of our little algebra knowledge and the wonderful CGAL::is_square.

Sunday afternoon we got a good place in top 50 mainly from many submitted problems that no team solved. At some point it seemed Unagi made a huge jump ahead of the competition while we lost about half of our score barely keeping in top 50. Until that point we had only submitted shifted unit square solution and the meta submission system wasn't going as smoothly. Seems our design wasn't prepared for the throttling and huge amount of requests that needed to be handled. Turns out a sqlite database was not a great technology choice if the download-new-tasks script has a lock on the db for several minutes blocking all other scripts.

While the top-down folding solver was progressing, the bottom-up efforts weren't going as quickly as needed to complete within the deadline, so we didn't apply the branch to master to avoid messing up everything. Attempting to brute-force some more complex problems we encountered strange segfault / precondition failure way deep within CGAL::join. With no prospect of fixing it, that bug almost killed us. It took quite some time until we were able to figure out an alternative way to join polygons using Polygon_set. Oddly enough now I can't reproduce it with a minimal example. 

Shortly after the leaderboard freeze, the whole meta-submission-tasking chain started working smoothly and our 'submitted perfect solutions' counter on the dashboard started to rise. We extended the move-rotate-fold brute force solver to an iterative deepening DFS and it could solve most problems with ~3 folds.

## Look, my crane got even more beautiful (0.11811)

<img src="https://raw.githubusercontent.com/tilsche/icfpcontest2016/post-mortem/figures/00101.txt_idfs.png_target.png" width="400px">

Turns out the most expensive operation was to compute the union and intersection for the resemblance, so we tried to optimize that - looking primarily for optimal solutions. After fixing a few more bugs introduced by "optimizations", two hours before the contest end, we got a breadth-first search that uses resemblance for prioritization. It was working very smoothly for some problems. In hindsight it was probably just good for the easy convex problems. We actually discussed convex problems, but never focused on writing a good solver for that. We got a few more perfect solutions from this solver, but for the last run it was tuned to use the number of folds in addition to the resemblance. That probably cost us a few more perfect solutions. We are very curious where we landed in the end. Hopefully the organizers don't actually hold back that info until September.

## The crane in it's final form (0.399535)

<img src="https://raw.githubusercontent.com/tilsche/icfpcontest2016/post-mortem/figures/00101.txt_bfs.png_target.png" width="400px">

# Conclusion

Overall we had a lot of fun and enjoyed the contest a lot. The task itself wasn't the most enjoyable for us, simply because of the level of geometry. Moving & rotating on hexadecimal coordinates was just a paradise compared to generalized reflection and rotation. Anyway it was great to work in the team in this special context and overall the contest went smooth. The back story wasn't a highlight, but at least it wasn't 2013. Looking forward to next year!

<img src="https://raw.githubusercontent.com/tilsche/icfpcontest2016/post-mortem/figures/zebra-infused-hamster-in-the-wild.jpg" width="500px">