WORLD UNIVERSITY OF BANGLADESH
Faculty of Science and Engineering
Department of Computer Science and Engineering
Program: B.Sc in Computer Science and Engineering, Batch: 66B
Final Examination: Fall 2025
Course Code: CSE 06123137
Course Title: DATABASE MANAGEMENT CONCEPTS

ANSWER SCRIPT

===================================================================

**Question 1: ER Diagrams**

**(a) Explain the following terms in the context of ER Diagrams:**

**(i) Entity:**
An entity is a real-world object or concept that can be distinctly identified and about which data can be stored in a database. Entities represent the basic building blocks of an ER diagram and typically correspond to nouns in the system description.

Key characteristics:

- Entities have attributes that describe their properties
- Each entity has a unique identity
- Entities are represented by rectangles in ER diagrams
- Examples: Student, Employee, Product, Customer

**(ii) Relationship:**
A relationship represents an association or connection between two or more entities. It describes how entities interact with each other in the system. Relationships capture the meaningful interactions between entities.

Key characteristics:

- Represented by diamond shapes in ER diagrams
- Can be binary (between two entities) or n-ary (between multiple entities)
- Have cardinality and participation constraints
- Examples: "enrolls in" (Student-Course), "works for" (Employee-Department)

**(b) Describe the concept of cardinality constraints in ER diagrams:**

Cardinality constraints specify the number of relationship instances that an entity can participate in. They define the numerical relationship between entities and are crucial for database design.

**Types of Cardinality Constraints:**

1. **One-to-One (1:1):**

   - Each entity in A is associated with at most one entity in B, and vice versa
   - Example: Person-Passport (one person has one passport)

2. **One-to-Many (1:N):**

   - Each entity in A can be associated with multiple entities in B, but each entity in B is associated with at most one entity in A
   - Example: Department-Employee (one department has many employees)

3. **Many-to-One (N:1):**

   - Multiple entities in A can be associated with one entity in B
   - Example: Employee-Department (many employees work in one department)

4. **Many-to-Many (M:N):**
   - Each entity in A can be associated with multiple entities in B, and vice versa
   - Example: Student-Course (many students enroll in many courses)

**Participation Constraints:**

- **Total Participation (double line):** Every entity must participate in the relationship
- **Partial Participation (single line):** Some entities may not participate

**(c) University System ER Diagram:**

**I. Entities, Attributes, and Relationships:**

**Entities and Attributes:**

1. **Student**

   - StudentID (Primary Key)
   - StudentName
   - Email
   - DateOfBirth
   - Major

2. **Course**

   - CourseID (Primary Key)
   - CourseName
   - Credits
   - CourseCode

3. **Instructor**

   - InstructorID (Primary Key)
   - InstructorName
   - Department
   - Email

4. **Advisor**
   - AdvisorID (Primary Key)
   - AdvisorName
   - Department
   - Specialization

**Relationships:**

1. **Enrolls_In** (between Student and Course)
2. **Teaches** (between Instructor and Course)
3. **Advises** (between Advisor and Student)

**II. Cardinality of Each Relationship:**

1. **Enrolls_In (Student - Course):**

   - Cardinality: Many-to-Many (M:N)
   - A student can enroll in multiple courses
   - A course can have multiple students enrolled

2. **Teaches (Instructor - Course):**

   - Cardinality: One-to-Many (1:N)
   - Each course is taught by exactly one instructor
   - One instructor can teach multiple courses

3. **Advises (Advisor - Student):**
   - Cardinality: Many-to-Many (M:N)
   - A student may have multiple advisors
   - An advisor can guide multiple students

**III. ER Diagram Structure:**

```
┌─────────────┐
│   STUDENT   │
│─────────────│
│ StudentID*  │
│ StudentName │
│ Email       │
│ DateOfBirth │
│ Major       │
└─────────────┘
       │
       │ M
       │
       ◇ Enrolls_In
       │
       │ N
       │
┌─────────────┐         1  ┌────────────┐
│   COURSE    │────────────◇  Teaches   ◇
│─────────────│            │            │
│ CourseID*   │            │            │
│ CourseName  │            │            N
│ Credits     │            │            │
│ CourseCode  │            │            │
└─────────────┘            └────────────┘
                                  │
                                  │
                           ┌──────────────┐
                           │  INSTRUCTOR  │
                           │──────────────│
                           │ InstructorID*│
                           │ InstructorName│
                           │ Department   │
                           │ Email        │
                           └──────────────┘

┌─────────────┐
│  ADVISOR    │
│─────────────│
│ AdvisorID*  │
│ AdvisorName │
│ Department  │
│Specialization│
└─────────────┘
       │
       │ M
       │
       ◇ Advises
       │
       │ N
       │
┌─────────────┐
│   STUDENT   │
└─────────────┘
```

**Legend:**

- Rectangles = Entities
- Diamonds (◇) = Relationships
- - = Primary Key
- Lines with M, N, 1 = Cardinality

===================================================================

**Question 2: Database Keys**

**(a) Define the following terms in the context of database keys:**

**(i) Super Key:**
A super key is a set of one or more attributes that, when taken collectively, can uniquely identify each tuple (row) in a relation (table). It is a superset that contains a candidate key.

**Characteristics:**

- Can have additional attributes beyond those strictly necessary for uniqueness
- Every relation has at least one super key
- May contain redundant attributes
- The set of all attributes in a relation always forms a super key

**Example:**
In a Student relation with attributes {StudentID, Name, Email, Phone}:

- {StudentID} is a super key
- {StudentID, Name} is a super key (but redundant)
- {Email} is a super key (if unique)
- {StudentID, Name, Email, Phone} is a super key

**(ii) Candidate Key:**
A candidate key is a minimal super key, meaning it is a super key with no redundant attributes. If any attribute is removed from a candidate key, it will no longer be able to uniquely identify tuples.

**Characteristics:**

- Minimal set of attributes for unique identification
- No proper subset of a candidate key can be a super key
- A relation can have multiple candidate keys
- Must satisfy uniqueness and irreducibility properties

**Example:**
In a Student relation:

- {StudentID} is a candidate key
- {Email} is a candidate key (if unique)
- {StudentID, Name} is NOT a candidate key (contains redundant attribute Name)

**(b) Why might a database designer choose one Candidate key as the Primary Key over other available Alternate Keys?**

A Primary Key is the candidate key selected to be the main identifier for a relation, while the remaining candidate keys become Alternate Keys. The selection criteria include:

**1. Simplicity and Minimalism:**

- Choose the key with the fewest attributes
- Single-attribute keys are preferred over composite keys
- Example: StudentID is better than {FirstName, LastName, DateOfBirth}

**2. Stability and Immutability:**

- Select keys whose values rarely or never change
- Avoid attributes that might need updates (e.g., email, phone number)
- StudentID (permanent) is better than Email (changeable)

**3. Size and Storage Efficiency:**

- Smaller data types are more efficient
- Integer keys are better than long string keys
- Reduces index size and improves query performance

**4. Meaningfulness vs. Meaninglessness:**

- Surrogate keys (system-generated) are often preferred
- Natural keys (meaningful attributes) may change or have privacy concerns
- Auto-increment IDs are stable and efficient

**5. Business Rules and Constraints:**

- Consider organizational requirements and policies
- Ensure the key aligns with business logic
- Account for future scalability

**6. Performance Considerations:**

- Primary keys are heavily indexed
- Choose keys that optimize query performance
- Consider foreign key relationships in other tables

**Example Decision:**
For an Employee relation with candidate keys {EmployeeID, SSN, Email}:

- **Choose EmployeeID** as Primary Key because:
  - Simple (single attribute)
  - Immutable (doesn't change)
  - Small (integer)
  - No privacy concerns
- **SSN** becomes Alternate Key (privacy concerns, sensitive data)
- **Email** becomes Alternate Key (may change)

**(c) Library Management System - Key Analysis:**

**Given Relation:**
BOOK_ISSUE(IssueID, MemberID, MemberName, BookID, BookTitle, LibrarianID)

**I. Identify all possible super keys:**

A super key must uniquely identify each tuple. Based on the constraints:

**Super Keys:**

1. {IssueID}
2. {IssueID, MemberID}
3. {IssueID, MemberName}
4. {IssueID, BookID}
5. {IssueID, BookTitle}
6. {IssueID, LibrarianID}
7. {IssueID, MemberID, MemberName}
8. {IssueID, MemberID, BookID}
9. {IssueID, MemberID, BookTitle}
10. {IssueID, MemberID, LibrarianID}
11. {IssueID, BookID, BookTitle}
12. {IssueID, BookID, LibrarianID}
13. ... and any combination containing IssueID

**Reasoning:**
Since each issuing transaction has a unique IssueID, any set containing IssueID will be a super key. IssueID alone or combined with any other attributes forms a super key.

**II. Determine the candidate key(s):**

A candidate key is a minimal super key with no redundant attributes.

**Candidate Key:**

- **{IssueID}** - This is the only candidate key

**Reasoning:**

- IssueID uniquely identifies each transaction
- It is minimal (cannot remove any attribute)
- No other attribute or combination is necessary when IssueID is present
- Other attributes (MemberID, BookID, etc.) are non-key attributes dependent on IssueID

**III. Identify the primary key, alternate key(s), and composite key(s):**

**Primary Key:**

- **{IssueID}** - Selected as the primary key because:
  - Unique for each transaction
  - Simple (single attribute)
  - Immutable and stable
  - Perfect identifier for book issue records

**Alternate Key(s):**

- **None** - Since there is only one candidate key, there are no alternate keys

**Composite Key(s):**

- **None** in the current relation structure

**Functional Dependencies:**

- IssueID → MemberID
- IssueID → MemberName
- IssueID → BookID
- IssueID → BookTitle
- IssueID → LibrarianID
- MemberID → MemberName (partial dependency)
- BookID → BookTitle (partial dependency)

**Note:** This relation has redundancy issues:

- MemberName depends on MemberID (should be in MEMBER table)
- BookTitle depends on BookID (should be in BOOK table)
- The relation violates 2NF due to partial dependencies
- Proper normalization would separate this into multiple tables

===================================================================

**Question 5: Normalization (MANDATORY)**

**(a) Provide examples of relations that satisfy 3NF but violate BCNF, and explain why BCNF is considered a stronger normal form:**

**Example 1: Student-Teacher-Subject Relation**

**Relation:**
R(StudentID, Subject, Teacher)

**Functional Dependencies:**

- {StudentID, Subject} → Teacher
- Teacher → Subject

**Explanation:**

- **Candidate Keys:** {StudentID, Teacher} and {StudentID, Subject}
- **3NF Analysis:**

  - For dependency {StudentID, Subject} → Teacher: Left side is a candidate key ✓
  - For dependency Teacher → Subject: Teacher is not a candidate key, BUT Subject is part of a candidate key (prime attribute)
  - Since the right side (Subject) is a prime attribute, this satisfies 3NF ✓

- **BCNF Analysis:**
  - For dependency Teacher → Subject: Teacher is NOT a super key
  - This violates BCNF because every determinant must be a super key ✗

**Problem:** If a teacher teaches only one subject, we have redundancy and potential anomalies.

**Example 2: Court Case Relation**

**Relation:**
COURT(CaseID, JudgeID, JudgeName, CourtRoom)

**Functional Dependencies:**

- {CaseID, JudgeID} → CourtRoom
- JudgeID → JudgeName
- CourtRoom → JudgeID

**Explanation:**

- **Candidate Key:** {CaseID, CourtRoom}
- **3NF Analysis:**

  - JudgeID → JudgeName: JudgeName is non-prime but depends on JudgeID
  - However, this is not a transitive dependency from the candidate key
  - The relation satisfies 3NF ✓

- **BCNF Analysis:**
  - For dependency JudgeID → JudgeName: JudgeID is not a super key
  - For dependency CourtRoom → JudgeID: CourtRoom is not a super key (though part of candidate key)
  - These violate BCNF ✗

**Why BCNF is Considered a Stronger Normal Form:**

**1. Stricter Determinant Requirements:**

- **3NF:** Allows non-key attributes to determine other non-key attributes if the right side is a prime attribute
- **BCNF:** ALL determinants must be super keys (no exceptions)

**2. Eliminates All Redundancy:**

- 3NF may still have redundancy when non-prime attributes depend on partial keys
- BCNF eliminates this residual redundancy completely

**3. Prevents Anomalies:**

- **Insertion Anomaly:** In 3NF example above, cannot add a teacher's subject without a student
- **Update Anomaly:** If teacher changes subject, must update multiple rows
- **Deletion Anomaly:** Deleting last student may lose teacher-subject information
- BCNF prevents these by ensuring dependency preservation

**4. Mathematical Rigor:**

- BCNF has a cleaner, more rigorous definition
- Every relation in BCNF is automatically in 3NF (but not vice versa)
- BCNF ensures that only keys determine other attributes

**Summary:**

- 3NF: X → A is allowed if X is a super key OR A is a prime attribute
- BCNF: X → A is allowed ONLY if X is a super key
- BCNF is stronger because it has no exceptions to the super key rule

**(b) Decompose and design the relation into tables that satisfy 1NF, 2NF, 3NF, and BCNF:**

**Given Relation:**
R(EmployeeID, DepartmentID, ManagerName, ManagerPhone)

**Functional Dependencies:**

- {EmployeeID, DepartmentID} → ManagerName
- ManagerName → ManagerPhone

**Step 1: Ensure 1NF (First Normal Form)**

**1NF Requirements:**

- All attributes must contain atomic (indivisible) values
- No repeating groups or arrays
- Each column must have a unique name
- Each row must be unique

**1NF Design:**

```
EMPLOYEE_DEPT_MANAGER(EmployeeID, DepartmentID, ManagerName, ManagerPhone)
```

**Primary Key:** {EmployeeID, DepartmentID}

**Analysis:**

- All attributes are atomic ✓
- No repeating groups ✓
- The relation is in 1NF ✓

**Problems in 1NF:**

- Contains partial dependencies (attributes depend on part of the key)
- Redundancy: ManagerPhone repeated for each manager
- Update/Insert/Delete anomalies present

---

**Step 2: Convert to 2NF (Second Normal Form)**

**2NF Requirements:**

- Must be in 1NF
- No partial dependencies (non-prime attributes must depend on the entire primary key)

**Analysis of Dependencies:**

- {EmployeeID, DepartmentID} → ManagerName (full dependency)
- ManagerName → ManagerPhone (non-key dependency)
- Since the primary key is composite, we need to check for partial dependencies

Actually, let's reconsider: Does ManagerName depend on only part of the key?

- If an employee in a department has a manager, the manager depends on the department
- Let's assume: DepartmentID → ManagerName (partial dependency)

**Decomposition for 2NF:**

**Table 1: EMPLOYEE_DEPARTMENT**

```
EMPLOYEE_DEPARTMENT(EmployeeID, DepartmentID)
```

- Primary Key: {EmployeeID, DepartmentID}
- Represents which departments each employee belongs to

**Table 2: DEPARTMENT_MANAGER**

```
DEPARTMENT_MANAGER(DepartmentID, ManagerName, ManagerPhone)
```

- Primary Key: {DepartmentID}
- Stores manager information for each department

**2NF Analysis:**

- No partial dependencies ✓
- All non-key attributes depend on the entire primary key ✓
- The schema is in 2NF ✓

**Problems in 2NF:**

- Transitive dependency: DepartmentID → ManagerName → ManagerPhone
- ManagerPhone depends on ManagerName, not directly on DepartmentID
- Update anomalies still exist if a manager's phone changes

---

**Step 3: Convert to 3NF (Third Normal Form)**

**3NF Requirements:**

- Must be in 2NF
- No transitive dependencies (non-prime attributes must not depend on other non-prime attributes)

**Analysis:**

- In DEPARTMENT_MANAGER: DepartmentID → ManagerName → ManagerPhone
- This is a transitive dependency ✗

**Decomposition for 3NF:**

**Table 1: EMPLOYEE_DEPARTMENT**

```
EMPLOYEE_DEPARTMENT(EmployeeID, DepartmentID)
```

- Primary Key: {EmployeeID, DepartmentID}

**Table 2: DEPARTMENT_MANAGER**

```
DEPARTMENT_MANAGER(DepartmentID, ManagerName)
```

- Primary Key: {DepartmentID}
- Foreign Key: ManagerName references MANAGER

**Table 3: MANAGER**

```
MANAGER(ManagerName, ManagerPhone)
```

- Primary Key: {ManagerName}

**3NF Analysis:**

- No partial dependencies ✓
- No transitive dependencies ✓
- All non-key attributes depend directly on the primary key ✓
- The schema is in 3NF ✓

**Lossless Decomposition Verification:**

- Can reconstruct original relation through natural joins
- EMPLOYEE_DEPARTMENT ⋈ DEPARTMENT_MANAGER ⋈ MANAGER = Original Relation ✓

---

**Step 4: Convert to BCNF (Boyce-Codd Normal Form)**

**BCNF Requirements:**

- Must be in 3NF
- For every functional dependency X → Y, X must be a super key

**Analysis of 3NF Schema:**

**Table 1: EMPLOYEE_DEPARTMENT**

- FD: {EmployeeID, DepartmentID} → all attributes
- {EmployeeID, DepartmentID} is a super key ✓

**Table 2: DEPARTMENT_MANAGER**

- FD: DepartmentID → ManagerName
- DepartmentID is a super key ✓

**Table 3: MANAGER**

- FD: ManagerName → ManagerPhone
- ManagerName is a super key ✓

**BCNF Analysis:**
All determinants are super keys in their respective relations ✓

**Final BCNF Schema:**

**Table 1: EMPLOYEE_DEPARTMENT**

```
EMPLOYEE_DEPARTMENT(EmployeeID, DepartmentID)
Primary Key: {EmployeeID, DepartmentID}
Foreign Key: DepartmentID references DEPARTMENT_MANAGER(DepartmentID)
```

**Table 2: DEPARTMENT_MANAGER**

```
DEPARTMENT_MANAGER(DepartmentID, ManagerName)
Primary Key: {DepartmentID}
Foreign Key: ManagerName references MANAGER(ManagerName)
```

**Table 3: MANAGER**

```
MANAGER(ManagerName, ManagerPhone)
Primary Key: {ManagerName}
```

**BCNF Verification:**

- All relations are in BCNF ✓
- Every determinant is a super key ✓
- No redundancy or anomalies ✓
- Lossless join decomposition maintained ✓

**Summary of Normalization Process:**

| Normal Form | Number of Tables | Key Changes                              |
| ----------- | ---------------- | ---------------------------------------- |
| 1NF         | 1                | Ensured atomic values                    |
| 2NF         | 2                | Removed partial dependencies             |
| 3NF         | 3                | Removed transitive dependencies          |
| BCNF        | 3                | Verified all determinants are super keys |

**Benefits Achieved:**

- ✓ Eliminated data redundancy
- ✓ Prevented insertion anomalies
- ✓ Prevented update anomalies
- ✓ Prevented deletion anomalies
- ✓ Maintained data integrity
- ✓ Ensured lossless decomposition

===================================================================

**Question 6: Database Management Systems**

**(a) What is DATABASE MANAGEMENT SYSTEM?**

A **Database Management System (DBMS)** is a software system that enables users to create, maintain, and manipulate databases efficiently and effectively. It acts as an intermediary between users and the database, providing a systematic and organized way to store, retrieve, update, and manage data.

**Key Characteristics:**

1. **Data Management:** Provides tools for defining, creating, and managing database structures
2. **Data Manipulation:** Enables insertion, updating, deletion, and retrieval of data
3. **Data Security:** Implements access controls and authentication mechanisms
4. **Data Integrity:** Enforces constraints and rules to maintain data accuracy
5. **Concurrency Control:** Manages simultaneous access by multiple users
6. **Backup and Recovery:** Provides mechanisms for data protection and restoration

**Examples of DBMS:**

- Relational DBMS: MySQL, PostgreSQL, Oracle, SQL Server, SQLite
- NoSQL DBMS: MongoDB, Cassandra, Redis
- Object-Oriented DBMS: db4o, ObjectDB

**Core Functions:**

- Data Definition (DDL - Data Definition Language)
- Data Manipulation (DML - Data Manipulation Language)
- Data Control (DCL - Data Control Language)
- Transaction Management
- Query Processing and Optimization

**(b) Mention advantages of using a DBMS over a traditional file-processing system:**

**1. Data Redundancy and Inconsistency Control:**

- **File System:** Same data stored in multiple files leads to redundancy and inconsistency
- **DBMS:** Centralized storage reduces redundancy; enforces consistency through constraints
- **Example:** Customer address stored once, not in multiple files

**2. Data Integrity:**

- **File System:** No automatic enforcement of data validity rules
- **DBMS:** Enforces integrity constraints (primary key, foreign key, check constraints)
- **Example:** Ensures student age is positive, email format is valid

**3. Data Security and Access Control:**

- **File System:** Limited security; file-level permissions only
- **DBMS:** Fine-grained access control at table, row, and column levels
- **Example:** HR can view salary data, but regular employees cannot

**4. Concurrent Access and Management:**

- **File System:** Difficult to handle simultaneous access; may cause data corruption
- **DBMS:** Advanced concurrency control mechanisms (locking, MVCC)
- **Example:** Multiple bank tellers can process transactions simultaneously without conflicts

**5. Data Independence:**

- **File System:** Application programs depend on file structure; changes require program modifications
- **DBMS:** Separates logical and physical data; changes to storage don't affect applications
- **Example:** Adding a new column doesn't break existing queries

**6. Efficient Data Access:**

- **File System:** Sequential scanning; inefficient for large datasets
- **DBMS:** Query optimization, indexing, and efficient algorithms
- **Example:** Finding a student record in milliseconds instead of scanning entire file

**7. Backup and Recovery:**

- **File System:** Manual backup; difficult to recover from failures
- **DBMS:** Automated backup, transaction logs, point-in-time recovery
- **Example:** Recover database to state just before system crash

**8. Data Sharing:**

- **File System:** Difficult to share data across applications
- **DBMS:** Multiple applications can access the same database simultaneously
- **Example:** Inventory system shared by sales, warehouse, and accounting departments

**9. Reduced Application Development Time:**

- **File System:** Developers must handle data management, validation, and security
- **DBMS:** Built-in functions reduce development effort
- **Example:** Use SQL queries instead of writing file handling code

**10. Standardization and Interoperability:**

- **File System:** Different file formats and structures
- **DBMS:** Standard query languages (SQL), protocols, and interfaces
- **Example:** Applications can use standard SQL across different databases

**(c) Explain the Three-Schema Architecture of DBMS with a diagram:**

The **Three-Schema Architecture** (also called ANSI-SPARC architecture) is a framework for database design that separates the user's view of the database from the physical storage. It provides a clear separation of concerns and enables data independence.

**The Three Levels:**

**1. External Level (View Level):**

- **Purpose:** Describes how individual users or user groups see the data
- **Content:** Multiple external schemas (user views)
- **Characteristics:**

  - Different users see different views of the same database
  - Provides data abstraction and security
  - Hides complexity from end users
  - Contains only relevant data for specific users

- **Example Views:**
  - Faculty View: StudentID, Name, Grades, Courses
  - Registrar View: StudentID, Name, Address, Fees, Enrollment
  - Student View: Own grades, schedule, personal information

**2. Conceptual Level (Logical Level):**

- **Purpose:** Describes what data is stored and relationships among data
- **Content:** One conceptual schema for entire database
- **Characteristics:**

  - Community view of entire database
  - Describes all entities, attributes, relationships, and constraints
  - Independent of physical storage details
  - Focuses on data structure and integrity

- **Example Schema:**
  - Tables: STUDENT, COURSE, ENROLLMENT, INSTRUCTOR
  - Relationships: Student enrolls in Courses, Instructor teaches Courses
  - Constraints: Primary keys, foreign keys, check constraints

**3. Internal Level (Physical Level):**

- **Purpose:** Describes how data is physically stored in the database
- **Content:** One internal schema describing physical storage
- **Characteristics:**

  - Deals with storage structures, indexes, and access paths
  - Specifies data organization on disk
  - Handles performance optimization
  - Closest to physical storage

- **Example Details:**
  - File organization (heap, sequential, hash)
  - Index structures (B-tree, hash index)
  - Storage allocation and compression
  - Data clustering and partitioning

**Diagram of Three-Schema Architecture:**

```
┌─────────────────────────────────────────────────────────────────┐
│                         EXTERNAL LEVEL                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  View 1      │  │  View 2      │  │  View N      │          │
│  │  (Faculty)   │  │  (Student)   │  │  (Admin)     │          │
│  │              │  │              │  │              │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└────────────┬────────────────┬────────────────┬──────────────────┘
             │                │                │
             │  External/     │                │
             │  Conceptual    │                │
             │  Mapping       │                │
             └────────────────┼────────────────┘
                              │
┌─────────────────────────────┼─────────────────────────────────┐
│                    CONCEPTUAL LEVEL                            │
│                                                                 │
│  ┌───────────────────────────────────────────────────────┐    │
│  │         Conceptual Schema                              │    │
│  │  - All Entities (Student, Course, Department)          │    │
│  │  - All Relationships (Enrolls, Teaches)                │    │
│  │  - All Constraints (Primary Keys, Foreign Keys)        │    │
│  │  - All Integrity Rules                                 │    │
│  └───────────────────────────────────────────────────────┘    │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              │  Conceptual/
                              │  Internal
                              │  Mapping
                              │
┌─────────────────────────────┼─────────────────────────────────┐
│                      INTERNAL LEVEL                            │
│                                                                 │
│  ┌───────────────────────────────────────────────────────┐    │
│  │         Internal Schema                                │    │
│  │  - File Organization (B-tree, Hash)                    │    │
│  │  - Index Structures                                    │    │
│  │  - Storage Allocation                                  │    │
│  │  - Data Compression                                    │    │
│  │  - Access Paths                                        │    │
│  └───────────────────────────────────────────────────────┘    │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │   STORED DATA    │
                    │   (Physical      │
                    │    Database)     │
                    └──────────────────┘
```

**Mappings Between Levels:**

**1. External/Conceptual Mapping:**

- Defines correspondence between external views and conceptual schema
- Enables data independence at the external level
- Allows different views to be derived from the same conceptual schema

**2. Conceptual/Internal Mapping:**

- Defines correspondence between conceptual schema and internal schema
- Enables physical data independence
- Allows physical storage changes without affecting conceptual schema

**Data Independence Provided:**

**1. Logical Data Independence:**

- **Definition:** Ability to change conceptual schema without affecting external schemas
- **Examples:**
  - Adding new entities or attributes
  - Modifying relationships
  - Adding new constraints
- **Benefit:** Applications remain unaffected when database structure changes

**2. Physical Data Independence:**

- **Definition:** Ability to change internal schema without affecting conceptual schema
- **Examples:**
  - Changing file organization
  - Adding or removing indexes
  - Moving to different storage devices
  - Modifying compression techniques
- **Benefit:** Performance improvements don't require application changes

**Why This Architecture is Crucial for Database System Evolution and Maintenance:**

**1. Separation of Concerns:**

- Users focus on their data needs (external level)
- Database administrators handle logical design (conceptual level)
- System administrators optimize performance (internal level)
- Each group works independently

**2. Flexibility and Adaptability:**

- Easy to modify one level without affecting others
- Supports evolving business requirements
- Enables incremental improvements and optimization

**3. Security and Access Control:**

- Different views provide customized access
- Users see only authorized data
- Sensitive information can be hidden in specific views

**4. Simplified Database Management:**

- Clear separation makes maintenance easier
- Changes can be localized to specific levels
- Reduces complexity of database administration

**5. Application Longevity:**

- Applications remain stable despite database changes
- Reduces cost of system maintenance
- Extends useful life of software systems

**6. Performance Optimization:**

- Physical changes (indexes, storage) don't affect applications
- Database can be tuned for performance without code changes
- Supports hardware upgrades and new technologies

**7. Multiple User Support:**

- Different user groups have customized views
- Concurrent development by multiple teams
- Supports diverse application requirements

**Real-World Scenario:**

Consider a university database:

- **External Level:**

  - Faculty sees: Courses they teach, student grades
  - Students see: Their own courses, grades, schedules
  - Administration sees: All data, statistics, reports

- **Conceptual Level:**

  - Complete schema: STUDENT, COURSE, ENROLLMENT, FACULTY, DEPARTMENT
  - All relationships and constraints defined

- **Internal Level:**
  - STUDENT table stored with B-tree index on StudentID
  - ENROLLMENT table partitioned by semester
  - Frequent queries optimized with materialized views

**Evolution Example:**

1. University adds online courses → Modify conceptual schema (add attributes)
2. Student and faculty views automatically updated via mapping
3. No changes needed in existing applications

This architecture is fundamental to modern database systems because it provides the flexibility, independence, and maintainability necessary for long-term system evolution.

===================================================================

**END OF ANSWER SCRIPT**

**Summary of Questions Answered:**

- Question 1: ER Diagrams (Entity, Relationship, Cardinality, University System)
- Question 2: Database Keys (Super Key, Candidate Key, Library System Analysis)
- Question 5: Normalization (3NF vs BCNF, Decomposition to BCNF) [MANDATORY]
- Question 6: DBMS (Definition, Advantages, Three-Schema Architecture)

**Total Questions Answered: 4 (as required)**
