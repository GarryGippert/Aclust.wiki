Welcome to the Aclust wiki!

I was challenged at one point in my career to provide an answer to the question: 'What does protein sequence space look like?' The concern expressed by one engineering colleague at that time was the possibility that an iterative approach to incorporating and classifying sequences info families based on similarity would grow continuously until all sequences were defined as belonging to a single gigantic family.

Knowing but not having personally demonstrated that wild-type biological sequence space was 'lumpy' and not continuous, and knowing something about distance geometry, I found the Sohnhammer & Hollich 2005 ScoreDist paper provided an initial pairwise sequence distance, and proceeded to visualize sequences as embedded points in orthogonal 3D space. Not only did this demonstrate (for fairly small sets of related proteins) that sequence space forms islands, the 3D visualization of sequence space was a hit among biologist colleagues.

I soon realized the Sohnhammer & Hollich ScoreDist could be improved if I normalized the distance to sequence length rather than alignment length, and before too long another colleague asked if I had a tree-building program on hand. The current source code for aclust.c contains a boiled-down version of the many iterations through this part of my career.

--Garry P. Gippert, March 24 2025. Danish Technical University, Department of Bioengineering. Enzyme Discovery group.
