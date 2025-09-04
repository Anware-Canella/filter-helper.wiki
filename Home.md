# Filter Helper Features
The main function is to get a item layout either from a line of blocks or a line of item frames (both types work), and later place them as either glowing item frames or blocks or set first item of hopper (only for <=8gt SS2 filters so far). The mod adds a few commands for you to invoke to use its features.
## _/filter scan block [index]_
This command scans item layout from a line of blocks and stores them into a list. It scans at your eye position and into the direction you are facing. The scanning ends when encountering air block or hitting a set amount of items (I think I set it to 300 maybe). To make it more efficient, you can store many lists, each will have an index. The index doesn't need to be in order, for example, if you have a 8 chest hall, you can store the 8 lists with indexes of:
0
1
2
3
101
102
103
104.
## _/filter scan frame [index]_
This command does the same thing as above but reads from item frames (both types work). The scanning starts also at the eye position and uses the horizontal direction you are facing, the item frames must be placed on sea lanterns and face the same direction. The scanning ends when encountering an empty frame or no more consecutive item frames are found.
