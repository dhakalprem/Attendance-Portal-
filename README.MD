## 📊🎓 Attendance Portal – ASP.NET + C# + SQL Server 

An Attendance Portal is a web application used by schools, colleges, or organizations to record and manage attendance online.

It is developed using:

ASP.NET

C#

SQL Server

HTML

CSS

DHTML

The portal helps teachers mark attendance and students view their attendance records online.

## 1️⃣ Purpose of Attendance Portal

The system helps manage:

Student records

Class attendance

Attendance reports

Monthly attendance percentage

Example attendance record:

Student: Rahul
Date: 10-03-2026
Subject: Programming
Status: Present

## 2️⃣ Types of Users

The system normally has three user roles.

## 1️⃣ Admin

Admin manages the system.

Admin functions:

Add teachers

Add students

Create classes

Generate attendance reports

## 2️⃣ Teacher

Teachers can:

Mark student attendance

Update attendance

View attendance reports

Example:

Class: BCA Semester 3
Date: 10-03-2026
Rahul → Present
Amit → Absent

## 3️⃣ Student

Students can:

Login to portal

View attendance percentage

View attendance history

Example:

Rahul
Total Classes: 50
Present: 45
Attendance: 90%

## 3️⃣ System Architecture

The project uses 3-tier architecture.

Presentation Layer
(ASP.NET Web Pages + HTML + CSS)

        ↓

Business Logic Layer
(C# Classes)

        ↓

Data Access Layer
(ADO.NET)

        ↓

Database
(SQL Server)

## 4️⃣ Project Structure

Example project folders:

AttendancePortal
│
├── Admin
│   ├── AddStudent.aspx
│   ├── AddTeacher.aspx
│   └── Reports.aspx
│
├── Teacher
│   ├── MarkAttendance.aspx
│   └── ViewAttendance.aspx
│
├── Student
│   └── AttendanceStatus.aspx
│
├── App_Code
│   ├── Student.cs
│   ├── Attendance.cs
│
└── Web.config

## 5️⃣ Database Design

Students Table

Students
---------
StudentId
Name
Course
Semester
Phone
Email

Teachers Table

Teachers
---------
TeacherId
Name
Subject
Phone
Email

Classes Table

Classes
--------
ClassId
Course
Semester
Subject
TeacherId

Attendance Table

Attendance
-----------
AttendanceId
StudentId
ClassId
Date
Status

Status values:

Present

Absent

## 6️⃣ ER Diagram

Teachers
   |
   | (1)
   |
   |------< Classes

Classes
   |
   | (1)
   |
   |------< Attendance >------ Students

Meaning:

One teacher → many classes

One class → many attendance records

One student → many attendance entries

## 7️⃣ Database Connection Example (C#)

Example using ADO.NET:

using System.Data.SqlClient;

string connectionString =
"Server=localhost;Database=AttendanceDB;Trusted_Connection=True;";

SqlConnection con = new SqlConnection(connectionString);

con.Open();

Response.Write("Database Connected");

con.Close();

## 8️⃣ Insert Attendance Example

string query = "INSERT INTO Attendance(StudentId,ClassId,Date,Status) VALUES(@sid,@cid,@date,@status)";

SqlCommand cmd = new SqlCommand(query, con);

cmd.Parameters.AddWithValue("@sid", studentId);
cmd.Parameters.AddWithValue("@cid", classId);
cmd.Parameters.AddWithValue("@date", DateTime.Now);
cmd.Parameters.AddWithValue("@status", "Present");

con.Open();
cmd.ExecuteNonQuery();
con.Close();

## 9️⃣ Display Attendance Report

string query = "SELECT * FROM Attendance";

SqlCommand cmd = new SqlCommand(query, con);

con.Open();

SqlDataReader reader = cmd.ExecuteReader();

while(reader.Read())
{
    Response.Write(reader["StudentId"]);
}

con.Close();

## 🔟 Example Workflow

Admin adds teachers and students
      ↓
Teacher logs into portal
      ↓
Teacher marks attendance
      ↓
Attendance stored in database
      ↓
Student logs in
      ↓
Student views attendance percentage

## 1️⃣1️⃣ System Features

✔ Student management
✔ Teacher management
✔ Online attendance marking
✔ Attendance reports
✔ Attendance percentage calculation
✔ Student portal access

## 1️⃣2️⃣ Real-World Usage

Attendance portals are used in:

Schools

Colleges

Universities

Training institutes

Some institutions also integrate attendance with biometric systems.

## ✅ Simple Explanation

An Attendance Portal built with ASP.NET and C# is a web application where teachers mark attendance and students can check their attendance records using a SQL Server database.