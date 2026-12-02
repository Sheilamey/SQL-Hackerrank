## Placements

Link: [HackerRank]https://www.hackerrank.com/challenges/placements/problem?isFullScreen=true)


Difficulty : Medium
DB Engine : MySQL

*********

## Intuition

Finding the names of students whose best friend has a higher salary offer than the student themselves, ordered by the best friend's salary in ascending order.

Because each student has a salary in Packages and a single best friend (Friend_ID) in Friends who also has a salary in Packages, the cleanest way to compare them is to join Packages twice—once for the student's own salary and once for the best friend's salary:

Identify each student and their best friend: Join Students (s) with Friends (f) on s.ID = f.ID.

Attach the student's salary: Join Packages (p_self) on s.ID = p_self.ID.

Attach the best friend's salary: Join Packages a second time (p_friend) on f.Friend_ID = p_friend.ID.

Filter and order: Keep rows where p_friend.Salary > p_self.Salary, output s.Name, and sort by p_friend.Salary ASC.


## Solution

```SQL
SELECT s.Name
FROM Students s
JOIN Friends f ON s.ID = f.ID
JOIN Packages p_self ON s.ID = p_self.ID
JOIN Packages p_friend ON f.Friend_ID = p_friend.ID
WHERE p_friend.Salary > p_self.Salary
ORDER BY p_friend.Salary ASC;
```