# dbms-normalization-lab
# DBMS Normalization Lab (1NF → 2NF → 3NF)
##Original Dataset
| Student ID | Name  | Email          | Major  | MajorHead    | CourseID | CourseTitle   | Credits | Grade | Building  | Room |
|------------|-------|----------------|--------|--------------|----------|---------------|---------|-------|-----------|------|
| S101       | Alice | alice@uni.edu  | CS     | Dr. Smith    | CS301    | Algorithms    | 4       | A     | Science   | 205  |
| S101       | Alice | alice@uni.edu  | CS     | Dr. Smith    | MATH201  | Linear Algebra| 3       | B     | Math Wing | 101  |
| S102       | Bob   | bob@uni.edu    | CS     | Dr. Smith    | CS301    | Algorithms    | 4       | C     | Science   | 205  |
| S103       | Carol | carol@uni.edu  | Physics| Dr. Lee      | PHYS101  | Mechanics     | 4       | A     | Science   | 301  |
| S103       | Carol | carol@uni.edu  | Physics| Dr. Lee      | MATH201  | Linear Algebra| 3       | A     | Math Wing | 101  |

##Functional Dependencies Identified
1. **StudentID → Name, Email, Major**
2. **Major → MajorHead**
3. **CourseID → CourseTitle, Credits, Building, Room**
4. **(StudentID, CourseID) → Grade**

##Normalization Process

### Step 1: First Normal Form (1NF)
- All attributes contain atomic values
- No repeating groups of columns
- Each row is unique
- **Conclusion**: Table already satisfies 1NF

###Step 2: Second Normal Form (2NF)
- **Problem**: Partial dependencies on composite key (StudentID, CourseID)
- **Solution**: Decompose into three tables:
  - **STUDENTS**(StudentID, Name, Email, Major, MajorHead)
  - **COURSES**(CourseID, CourseTitle, Credits, Building, Room)
  - **ENROLLMENTS**(StudentID, CourseID, Grade)
- **Result**: 2NF achieved

###Step 3: Third Normal Form (3NF)
- **Problem**: Transitive dependency: StudentID → Major → MajorHead
- **Solution**: Create separate Majors table
- **Final 3NF Schema**:
  1. **MAJORS**(Major, MajorHead)
  2. **STUDENTS**(StudentID, Name, Email, Major)
  3. **COURSES**(CourseID, CourseTitle, Credits, Building, Room)
  4. **ENROLLMENTS**(StudentID, CourseID, Grade)
- **Result**: 3NF achieved

##Installation & Execution

### Prerequisites
- MySQL Server
- Terminal/Command Line access

### Quick Start
```bash
# Clone the repository
git clone https://github.com/jessicabudhathoki305-dot/dbms-normalization-lab.git
cd dbms-normalization-lab

# Make the script executable
chmod +x run_lab.sh

# Run the lab
./run_lab.sh
