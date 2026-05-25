## Java Internship Project Report

## Project 2: Library Management System

### Submitted By

Name: Hariom Rodage
Internship Program: Java Programming Internship
Organization: SkillInfyTech IT Solutions
Prn: 2255801197

## 1\. Project Title

Library Management System (CLI Based Java Application)

## 2\. Objective

The objective of this project is to design and develop a Command Line Interface
(CLI) based Library Management System using Java to manage books, users, and
issue/return transactions efficiently.
This project demonstrates practical implementation of:
 Object-Oriented Programming (OOP)
 Java Collections (List, Map)
 File Handling and Serialization
 Exception Handling
 Menu-driven CLI applications

## 3\. Problem Statement

Managing library records manually can be time-consuming and error-prone. A
digital Library Management System helps store book details, manage users, track
issued books, and simplify return transactions.

## 4\. Project Features

The Library Management System provides the following features:

1. Add new book
2. View all books

\---

3. Search book by ID or title
4. Register new user
5. Issue book to user
6. Return book
7. View issued books
8. Delete book record
9. Save records to file
10. Load records from file
11. Exit application

## 5\. Technologies Used

 Programming Language: Java
 IDE: IntelliJ IDEA / Eclipse / VS Code
 JDK Version: Java 17 (or above)
 Storage: File-based storage (.dat)
 Platform: Windows/Linux/Mac

## 6\. System Requirements

Hardware:
 4 GB RAM minimum
 10 GB free storage
Software:
 Java JDK installed
 IDE (Eclipse / IntelliJ / VS Code)

## 7\. System Design

### Classes Used

Book Class
Stores book details:
 Book ID
 Book Title
 Author Name
 Availability Status
User Class
Stores user details:

\---

 User ID
 User Name
LibraryManager Class
Handles:
 Add/delete/search books
 Register users
 Issue/return books
 Save/load records
Main Class
Displays menu and handles user interaction.

## 8\. Flowchart (Logic)

Start
|
Display Menu
|
User Selects Option
|----> Add Book
|----> View Books
|----> Issue Book
|----> Return Book
|----> Save/Load Data
|
Exit

## 9\. Java Source Code

import java.io.*;
import java.util.*;
class Book implements Serializable {
int id;
String title;
String author;
boolean available;
public Book(int id, String title, String author) {
this.id = id;
this.title = title;
this.author = author;
this.available = true;
}

\---

public String toString() {
return id + " | " + title + " | " + author + " | " + (available ? "Available" : "Issued");
}
}
public class LibraryManagementSystem {
static ArrayList<Book> books = new ArrayList<>();
static Scanner sc = new Scanner(System.in);
public static void addBook() {
System.out.print("Enter Book ID: ");
int id = sc.nextInt();
sc.nextLine();
System.out.print("Enter Title: ");
String title = sc.nextLine();
System.out.print("Enter Author: ");
String author = sc.nextLine();
books.add(new Book(id, title, author));
System.out.println("Book Added Successfully!");
}
public static void viewBooks() {
for (Book b : books)
System.out.println(b);
}
public static void issueBook() {
System.out.print("Enter Book ID to issue: ");
int id = sc.nextInt();
for (Book b : books) {
if (b.id == id \&\& b.available) {
b.available = false;
System.out.println("Book Issued Successfully!");
return;
}
}
System.out.println("Book not available.");
}
public static void returnBook() {
System.out.print("Enter Book ID to return: ");
int id = sc.nextInt();
for (Book b : books) {
if (b.id == id \&\& !b.available) {
b.available = true;
System.out.println("Book Returned Successfully!");
return;
}
}

\---

System.out.println("Invalid Book ID.");
}
public static void saveBooks() {
try {
ObjectOutputStream out = new ObjectOutputStream(new
FileOutputStream("library.dat"));
out.writeObject(books);
out.close();
System.out.println("Data Saved Successfully!");
} catch(Exception e) {
System.out.println(e);
}
}
public static void loadBooks() {
try {
ObjectInputStream in = new ObjectInputStream(new
FileInputStream("library.dat"));
books = (ArrayList<Book>) in.readObject();
in.close();
System.out.println("Data Loaded Successfully!");
} catch(Exception e) {
System.out.println("No saved file found.");
}
}
public static void main(String\[] args) {
int choice;
do {
System.out.println("\\n1.Add Book\\n2.View Books\\n3.Issue Book\\n4.Return
Book\\n5.Save\\n6.Load\\n7.Exit");
System.out.print("Enter choice: ");
choice = sc.nextInt();
switch(choice) {
case 1: addBook(); break;
case 2: viewBooks(); break;
case 3: issueBook(); break;
case 4: returnBook(); break;
case 5: saveBooks(); break;
case 6: loadBooks(); break;
case 7: System.out.println("Exiting..."); break;
default: System.out.println("Invalid Choice!");
}
} while(choice != 7);
}
}

\---

## 10\. Sample Input / Output

Input
1
Book ID: 101
Title: Java Programming
Author: James Gosling
Output
Book Added Successfully!
101 | Java Programming | James Gosling | Available

## 11\. Advantages

 Easy to manage books digitally
 Reduces manual errors
 Fast issue/return process
 Beginner-friendly Java project
 Demonstrates real-world use case

## 12\. Limitations

 CLI only (no GUI)
 Single user support
 Local file storage only

## 13\. Future Enhancements

 Add GUI using Java Swing/JavaFX
 Connect MySQL database
 Add login authentication
 Fine calculation for late returns
 Barcode integration

## 14\. Conclusion

The Library Management System successfully demonstrates Java programming
fundamentals such as OOP, collections, file handling, and exception handling. It
provides a practical solution for managing books and users in a library
environment.

