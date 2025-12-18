WORLD UNIVERSITY OF BANGLADESH
Faculty of Science and Engineering
Department of Computer Science and Engineering
Program: B.Sc in Computer Science and Engineering, Batch: 66B
Final Examination: Fall 2025
Course Code: CSE 06123137 Time: 2 hours
Course Title: DATABASE MANAGEMENT CONCEPTS Full Marks: 40
Answer any 4 (Four) of the following questions including question 5. Number shown in the right
margin indicate full marks for the particular question or parts thereof
1. (a) Explain the following terms in the context of ER Diagrams:
(i) Entity (ii) Relationship
2
(b) Describe the concept of cardinality constraints in ER diagrams. 3
(c) Consider a university system where each Student enrolls in multiple
Courses, and each Course is taught by exactly one Instructor. A student may
have multiple Advisors, and an advisor can guide multiple students. Now
your tasks are:
I. Identify the entities, attributes, and relationships.
II. Determine the cardinality of each relationship.
III. Draw the ER diagram structure for the scenario.
5
2. (a) Define the following terms in the context of database keys:
(i) Super Key (ii) Candidate Key
2
(b) Why might a database designer choose one Candidate key as the Primary
Key over other available Alternate Keys?
3
(c) Consider the following relation schema for a Library Management System:
BOOK_ISSUE(IssueID, MemberID, MemberName, BookID, BookTitle,
LibrarianID)
Given the following constraints:
● Each library member is uniquely identified by MemberID.
● Each book is uniquely identified by BookID.
● Each issuing transaction has a unique IssueID.
● Each book issue is processed by exactly one librarian, uniquely
identified by LibrarianID.
● A member can borrow multiple books, but each issue record refers to
only one book at a time.
Now your tasks are:
I. Identify all possible super keys for the relation.
II. Determine the candidate key(s).
III. Identify the primary key, alternate key(s), and any composite key(s)
(if applicable).
5
Page 1 of 3
3. (a) How does Join dependency differ from Functional dependency? 4
(b) Consider the relation schema: R(P, Q, R, S, T); and the following set of
dependencies:
PQ -> R
R -> S
P ->-> T (P multivaluedly determines T)
S -> Q
I. Classify each dependency as functional, trivial, non-trivial, partial, or
transitive where applicable.
II. Identify whether the MVD P ->-> T leads to any lossless join
requirement.
6
4. (a) Explain the key differences between INNER JOIN and NATURAL JOIN.
When would you choose one over the other in practical database
applications?
4
(b) Consider the following two relational tables:
STUDENT(StudentID, StudentName, DeptID)
DEPARTMENT(DeptID, DeptName, Location)
I. Write an SQL query using an INNER JOIN to list all students along
with their department names.
II. Describe how a SELF JOIN could be applied in a scenario where
each department has a senior department that it reports to (assume an
additional attribute ParentDeptID). Provide the logical explanation
(query not required).
6
5. (a) Provide examples of relations that satisfy 3NF but violate BCNF, and
explain why BCNF is considered a stronger normal form.
4
(b) Consider the relation:
R(EmployeeID, DepartmentID, ManagerName, ManagerPhone)
with the following functional dependencies:
EmployeeID, DepartmentID →ManagerName
ManagerName→ManagerPhone
Decompose and design the relation into tables that satisfy correspondingly
1NF, 2NF, 3NF and BCNF, ensuring lossless decomposition.
6
Page 2 of 3
6. (a) What is DATABASE MANAGEMENT SYSTEM? 2
(b) Mention advantages of using a DBMS over a traditional file-processing
system.
3
(c) Explain the Three-Schema Architecture of DBMS with a diagram. Discuss
how this architecture provides data independence and why it is crucial for
database system evolution and maintenance.
5
Page 3 of 3