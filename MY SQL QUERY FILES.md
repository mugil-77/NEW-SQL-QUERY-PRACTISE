&nbsp;CREATE TABLE Students (

&nbsp;   StudentID INT PRIMARY KEY,

&nbsp;   Name VARCHAR(50),

&nbsp;   Age INT,

&nbsp;   Major VARCHAR(50)

&nbsp;);

&nbsp;CREATE TABLE Courses (

&nbsp;   CourseID INT PRIMARY KEY,

&nbsp;   CourseName VARCHAR(50),

&nbsp;   Credits INT

&nbsp;);

&nbsp;CREATE TABLE Enrollments (

&nbsp;   EnrollmentID INT PRIMARY KEY,

&nbsp;   StudentID INT,

&nbsp;   CourseID INT,

&nbsp;   Grade CHAR(2),

&nbsp;   FOREIGN KEY (StudentID) REFERENCES Students(StudentID),

&nbsp;   FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)

&nbsp;);





**RESULT : STUDENT**



| Column    | Data Type   | Constraint  |                  

| --------- | ----------- | ----------- |

| StudentID | INT         | PRIMARY KEY |

| Name      | VARCHAR(50) | —           |

| Age       | INT         | —           |

| Major     | VARCHAR(50) | —           |



COURSES 



| Column     | Data Type   | Constraint  |

| ---------- | ----------- | ----------- |

| CourseID   | INT         | PRIMARY KEY |

| CourseName | VARCHAR(50) | —           |

| Credits    | INT         | —           |



ENROLLMENTS 



| Column       | Data Type | Constraint                          |

| ------------ | --------- | ----------------------------------- |

| EnrollmentID | INT       | PRIMARY KEY                         |

| StudentID    | INT       | FOREIGN KEY → `Students(StudentID)` |

| CourseID     | INT       | FOREIGN KEY → `Courses(CourseID)`   |

| Grade        | CHAR(2)   | —                                   |



QUERY 1 : LIST OF ALL STUDENTS



| StudentID | Name    | Age | Major            |

| --------- | ------- | --- | ---------------- |

| 1         | Alice   | 20  | Computer Science |

| 2         | Bob     | 22  | Mathematics      |

| 3         | Charlie | 21  | Physics          |

| 4         | Dhaya   | 23  | Computer Science |



QUERY 2 : LIST OF ALL COURSES 



| CourseID | CourseName        | Credits |

| -------- | ----------------- | ------- |

| 101      | Database Systems  | 3       |

| 102      | Algorithms        | 4       |

| 103      | Linear Algebra    | 3       |

| 104      | Operating Systems | 4       |





QUERY 3 : LIST OF ALL ENROLLMENTS



| Name    | CourseName        | Grade |

| ------- | ----------------- | ----- |

| Chotu   | Database Systems  | A     |

| Chotu   | Algorithms        | B+    |

| Bob     | Linear Algebra    | A-    |

| Charlie | Database Systems  | B     |

| Charlie | Operating Systems | A     |

| Dhaya   | Algorithms        | A+    |

| Dhaya   | Linear Algebra    | B     |





CREATE TABLE Departments (

&nbsp;   DeptID INT PRIMARY KEY,

&nbsp;   DeptName VARCHAR(50)

&nbsp;);



| Column   | Data Type   | Constraint  |

| -------- | ----------- | ----------- |

| DeptID   | INT         | PRIMARY KEY |

| DeptName | VARCHAR(50) | —           |





EXAMPLE : 



| Name    | Major            | DeptName         |

| Chotu   | Computer Science | Computer Science |

| Bob     | Mathematics      | Mathematics      |

| Charlie | Physics          | Physics          |

| Dhaya   | Computer Science | Computer Science |





ALTER TABLE Students ADD Email VARCHAR(100);



Before:



| StudentID | Name  | Age | Major            | DeptID |

| 1         | Alice | 20  | Computer Science | 1      |

| 2         | Bob   | 22  | Mathematics      | 2      |



After Adding Email :



| StudentID | Name  | Age | Major            | DeptID | Email |

| 1         | Alice | 20  | Computer Science | 1      | NULL  |

| 2         | Bob   | 22  | Mathematics      | 2      | NULL  |





After the updation process : 



| StudentID | Name  | Age | Major            | DeptID | Email              |                                        

| 1         | Alice | 20  | Computer Science | 1      | \[alice@example.com]|

| 2         | Bob   | 22  | Mathematics      | 2      | \[bob@example.com]  |





INSERT INTO Students (StudentID, Name, Age, Major)

&nbsp;VALUES (1, 'Alice', 20, 'Computer Science');



| StudentID | Name  | Age | Major            |

| 1         | Alice | 20  | Computer Science |





&nbsp;UPDATE Students SET Major = 'Data Science' WHERE StudentID = 1;



| StudentID | Name  | Age | Major        |

| 1         | Alice | 20  | Data Science |





&nbsp;DELETE FROM Students WHERE Age < 18;



&nbsp;Alice is 20 (No Delete)



&nbsp;SELECT Name, Major FROM Students WHERE Age > 19;



| Name  | Major        |

| Alice | Data Science |





SELECT AVG(Age) AS AvgAge FROM Students;

SELECT Major, COUNT(\*) AS StudentCount

FROM Students



| AvgAge|

| 20.0  |





GROUP BY Major

HAVING COUNT(\*) > 5;(NO)

SELECT \* FROM Students WHERE Age > 20 AND Major = 'Computer Science';(NO)



SELECT Name, Grade,

RANK() OVER (ORDER BY Grade DESC) AS RankInClass

FROM Enrollments ;



| Name    | Grade | RankInClass |

| Diana   | A+    | 1           |

| Alice   | A     | 2           |

| Charlie | A     | 2           |

| Bob     | A-    | 4           |

| Alice   | B+    | 5           |

| Charlie | B     | 6           |

| Diana   | B     | 6           |



SELECT s.Name, c.CourseName

FROM Students s

INNER JOIN Enrollments e ON s.StudentID = e.StudentID

INNER JOIN Courses c ON e.CourseID = c.CourseID ;



| Name  | CourseName       |

| Alice | Database Systems |

| Alice | Algorithms       |

| …     | …                |





&nbsp;SELECT s.Name, c.CourseName

&nbsp;FROM Students s

&nbsp;LEFT JOIN Enrollments e ON s.StudentID = e.StudentID

&nbsp;LEFT JOIN Courses c ON e.CourseID = c.CourseID;

&nbsp;

&nbsp;RESULT :NULL
 

&nbsp;SELECT s.Name, c.CourseName

&nbsp;FROM Students s CROSS JOIN Courses c;



&nbsp;SELECT s1.Name AS Student1, s2.Name AS Student2

&nbsp;FROM Students s1

&nbsp;JOIN Students s2 

&nbsp; ON s1.Major = s2.Major 

&nbsp;AND s1.StudentID <> s2.StudentID;

&nbsp;

&nbsp;SELECT Major, STRING\_AGG(Name, ', ') AS Students

&nbsp;FROM Students

&nbsp;GROUP BY Major;

&nbsp;

| Major       | Students|

| Data Science| Alice   |





SELECT Major, GROUP\_CONCAT(Name, ', ') AS Students

FROM Students

GROUP BY Major;

SELECT Name FROM Students

WHERE Age > (SELECT AVG(Age) FROM Students);





&nbsp;Write an SQL query to fetch the names of students who have received grade ‘A’ in 

at least one course :

&nbsp;SELECT Name FROM Students s

&nbsp;WHERE EXISTS (

&nbsp;  SELECT \* FROM Enrollments e

&nbsp;  WHERE e.StudentID = s.StudentID AND e.Grade = 'A'

&nbsp;);

&nbsp;SELECT Major, AvgAge

&nbsp;FROM (SELECT Major, AVG(Age) AS AvgAge FROM Students GROUP BY Major) t;

&nbsp;SELECT Name FROM Students

&nbsp;UNION

&nbsp;SELECT CourseName FROM Courses;



SELECT Name 

FROM Students s

WHERE EXISTS (

&nbsp;  SELECT \* FROM Enrollments e

&nbsp;  WHERE e.StudentID = s.StudentID AND e.Grade = 'A'

);

&nbsp; 

RESULT : 

| Name    |

| Alice   |

| Charlie |



SELECT Major, AvgAge

FROM (

&nbsp;  SELECT Major, AVG(Age) AS AvgAge 

&nbsp;  FROM Students 

&nbsp;  GROUP BY Major

) t;



RESULT :



| Major            | AvgAge |

| Computer Science | 21.5   |

| Mathematics      | 22.0   |

| Physics          | 21.0   |



SELECT Name FROM Students

UNION

SELECT CourseName FROM Courses;



RESULT : 



|(Name) (CoursName)    |

| Alice                |

| Bob                  |

| Charlie              |

| Diana                |

| Database Systems     |

| Algorithms           |

| Linear Algebra       |

| Operating Systems    |





SELECT StudentID FROM Enrollments

&nbsp;INTERSECT

&nbsp;SELECT StudentID FROM Students;

&nbsp;finds students who are registered in the university but not enrolled in any 

course yet.

&nbsp;SELECT StudentID FROM Students

&nbsp;EXCEPT

&nbsp;SELECT StudentID FROM Enrollments;

&nbsp;ALTER TABLE Students ADD CONSTRAINT AgeCheck CHECK (Age >= 17);

&nbsp;ALTER TABLE Students DROP CONSTRAINT AgeCheck ;



SELECT StudentID FROM Enrollments

INTERSECT

SELECT StudentID FROM Students;



RESULT : 



| StudentID |

| 1         |

| 2         |

| 3         |

| 4         |



SELECT StudentID FROM Students

EXCEPT

SELECT StudentID FROM Enrollments;



RESULT :

StudentID (none)



ALTER TABLE Students 

ADD CONSTRAINT AgeCheck CHECK (Age >= 17);

ALTER TABLE Students 

DROP CONSTRAINT AgeCheck;





BEGIN;

INSERT INTO Enrollments VALUES (101, 1, 101, 'A');

UPDATE Students SET Major = 'AI' WHERE StudentID = 1;

COMMIT;

CREATE INDEX idx\_student\_major ON Students(Major);

DROP INDEX idx\_student\_major;

after indexing:(use of index-fast search- by database query optimizer)

SELECT \* FROM Students

WHERE Major = 'Data Science';

SELECT Name, Age FROM Students;

Apply condition to each row+Aggregation:

SELECT \* FROM Students

WHERE Age > 20;

Groups rows with the same values into summary rows:

SELECT Major, COUNT(\*) 

FROM Students

GROUP BY Major;

Filter aggregate results:

SELECT Major, COUNT(\*) FROM Students

GROUP BY Major

HAVING COUNT(\*) > 5;

Sorts query results (default ASC = ascending):

SELECT Name, Age FROM Students

ORDER BY Age DESC;

Sorting is done hierarchically → first by Age (DESC), then by Name (ASC):

SELECT Name, Age FROM Students

ORDER BY Age DESC, Name ASC;



| StudentID | Name    | Age | Major   | … |

| 2         | Bob     | 22  | Math    |   |

| 3         | Charlie | 21  | Physics |   |

| 4         | Diana   | 23  | CS      |   |



SELECT Major, COUNT(\*) 

FROM Students

GROUP BY Major;



| Major            | COUNT |

| AI               | 1     |

| Mathematics      | 1     |

| Physics          | 1     |

| Computer Science | 1     |



SELECT Major, COUNT(\*) 

FROM Students

GROUP BY Major

HAVING COUNT(\*) > 5;

SELECT Name, Age 

FROM Students

ORDER BY Age DESC;



| Name    | Age |

| Diana   | 23  |

| Bob     | 22  |

| Charlie | 21  |

| Alice   | 20  |



SELECT Name, Age 

FROM Students

ORDER BY Age DESC, Name ASC;



| Name    | Age |

| Diana   | 23  |

| Bob     | 22  |

| Charlie | 21  |

| Alice   | 20  |



-- MySQL / PostgreSQL

SELECT \* FROM Students LIMIT 5;



-- SQL Server

SELECT TOP 5 \* FROM Students;



-- Oracle

SELECT \* FROM Students FETCH FIRST 5 ROWS ONLY;



SELECT s.Name, c.CourseName

FROM Students s

INNER JOIN Enrollments e ON s.StudentID = e.StudentID

INNER JOIN Courses c ON e.CourseID = c.CourseID;





| Name    | CourseName        |

| Alice   | Database Systems  |

| Alice   | Algorithms        |

| Bob     | Linear Algebra    |

| Charlie | Database Systems  |

| Charlie | Operating Systems |

| Diana   | Algorithms        |

| Diana   | Linear Algebra    |



SELECT StudentID FROM Students

UNION

SELECT StudentID FROM Enrollments;

WITH AvgAge AS (

&nbsp;  SELECT AVG(Age) AS AgeValue FROM Students

)

SELECT \* 

FROM Students 

WHERE Age > (SELECT AgeValue FROM AvgAge);



| StudentID | Name  | Age | Major            |

| 2         | Bob   | 22  | Mathematics      |

| 4         | Diana | 23  | Computer Science |





