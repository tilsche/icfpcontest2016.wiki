[Problem Description PDF](https://drive.google.com/file/d/0BwQpNipA7igIa0lhUjEwV3FBOTg/view)

General Remarks
===============                                                                                                                                                               
                                                                                                                                                                              
* Impossible folds are allowed (those that require paper to penetrate each other)                                                                                             
* x and y coordinates are fractions a/b, c/d                                                                                                                                  
* Size of a solution file is the number of non-space ASCII chars                                                                                                              
* Playground: http://2016sv.icfpcontest.org/play                                                                       
                                                                                                                                                                              
Problem Specification                                                                                                                                                         
=====================                                                                                                                                                         
                                                                                                                                                                              
* Each problem is specified as the silhouette of the origami                                                                                                                  
                                                                                                                                                                              
    Silhouette: 2-dim figure (ASCII text)
                Consists of 1 or more poligons.

                Counter-clockwise polygons have area
                Clock-wise polygons are holes in the silhouette

                Data:
                Number of polygons
                foreach polygon: number of vertices
                    for each vertex: coordinates as a/b,c/d

    Skeleton: set of edges and folding line segments of the origami

                Data:
                Number of line segments
                for each line segment: a/b,c/d e/f,g/h (with a space)

* A skeleton spec must have the minimum number of line segments
* Any two line segments on the same line have to be disjoint

Solution Specification
======================

* A solution is a mapping that produces the problem silhouette

* An origami consists of facet polygons created as the result of folding paper
* All components of an origami such as facet polygons, their edges and vertices have two positions, one at the *source* and at their *destination*
* The source position is where the paper square is located at (0,0) (1,0) (1,1) (0,1) and the destination position is where the paper is folded to form the silhouette

* Solution:
  * The source positions part
  * The facets part
  * The destination positions part


* Source positions Part
  * Vertices of an origami are indexed by integers starting from 0

    Number of vertices
    for each vertex: its coordinate

* The facets part
  * Consists of facet polygons, specified by indices of vertices
  * Clockwise and counter-clockwise are both positive area here

    Number of facets
    for each facet: the number of vertices and the list of vertices separated by a space

* The destination positions part
  * Destination coordinates of the vertices in ascending order

Valid Solutions
---------------
Satisfy all of the following

* All the source positions of the vertices are within the initial square spanned by the four vertices (0,0), (1,0), (1,1), (0,1).
* No coordinate appears more than once in the source positions part. 
* Any edge of any facet has length greater than zero
* At source positions, if two different edges share a point, the point should always be one  of the endpoints for both the edges. That is, an edge touching another edge, or edges crossing each other are prohibited.
* All facet polygons are simple; a facet polygon’s perimeter must not intersect itself.  
* Every facet at source position maps to its destination position, by a congruent 
transformation that maps its source vertices to corresponding destination vertices. 
* At source position, the intersection set of any two different facets has zero area. 
* At source position, the union set of all facets exactly matches the initial square. 
* The size of the solution is no larger than Bs = 5000 Bytes.

A solution is normalized if and only if it satisfies all of the following conditions: 

* It is valid. 
* At source position, if two different facets share an edge for a length greater than 0, then the intersection set of those two facets at destination positions must have an area greater than 0. In other words, if an edge separates two facets, you should always fold the origami at that edge.

Conversely, the following properties of an origami are irrelevant to its validity and normality: 
* The skeleton of the origami.
* Whether its destination silhouette fits within the source position (0,0), (1,0), (1,1), (0,1) or not. 
* Whether the destination position can be reached just by folding the paper, or it requires parallel transformation and/or rotation of the paper to be reached. 
* Whether the paper is not folded at all. 

Solution Evaluation
-------------------

Resemblance = area_and / area_or

Scoring
-------

* Perfect solution means resemblance = 1.0
* Problem-setting team receives `(5000 - s) / n` points, where s is the size of the problem and n the number of teams that submitted a perfect solution
* The sum of scores for all imperfect solution times is `s / n`