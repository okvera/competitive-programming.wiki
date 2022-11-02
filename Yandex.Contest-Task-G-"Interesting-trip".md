[Yandex.Contest](https://contest.yandex.ru/contest/8458/problems/G/) **Task G. "Interesting trip"**<br/><br/>
_Task_<br/>
There is no secret that some programmers do love travelling. The well-known programmer Peter is also very fond of travelling, visiting museums and sightseeing in other cities.
He prefers to use a car for movements between cities.  At the same time he fuels his car only at city stations, not at road stations. That's why he chooses routes very carefully so the car does not stall on the road. One more thing that Peter is a very important member of the team, so he can not afford to travel for too long time. He decided to write a program that helps him to choose next trip. But since he has too many other tasks now, he asked you to help him. The distance between two cities is the sum of the modules of the difference for each of the coordinates. There are roads between any pair of cities.

_Input_<br/>
The input data first line contains the number of cities _n_ (2≤n≤1000). The next _n_ lines contain two integers: the coordinates of each city, not exceeding a billion in absolute value. All cities are numbered from 1 to _n_ in the same order they entered. The next line contains a positive integer _k_, not exceeding two billions - the maximum distance between cities Peter can overcome without refueling his car. The last line stores two different integers which are the number of the city Peter is coming from and the number on the city he is going to.

_Output_<br/>
If there are paths that satisfy the described above conditions, then print the minimum number of roads that need to be passed from the starting point to the final one. If the path does not exist, ptint -1.

**Solution**<br/>
Algorithm: Breadth-first search<br/>
[Code](https://github.com/okvera/competitive-programming/blob/main/Yandex.Contest/BFS.cpp)
