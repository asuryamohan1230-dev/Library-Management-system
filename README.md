# Library-Management-system

import java.util.ArrayList;
import java.util.Scanner;

class Book {
    int id;
    String title, author;
    boolean issued = false;
    Book(int id, String title, String author) {
        this.id = id; this.title = title; this.author = author;
    }
    void display() {
        System.out.println(id + " | " + title + " | " + author + " | " + (issued ? "Issued" : "Available"));
    }
}

public class LibraryManagementSystem {
    static ArrayList<Book> books = new ArrayList<>();
    static Scanner sc = new Scanner(System.in);
    static Book find(int id) {
        for (Book b : books) if (b.id == id) return b;
        return null;
    }
    static int readId() {
        while (true) {
            System.out.print("Enter book ID: ");
            try { return Integer.parseInt(sc.nextLine().trim()); }
            catch (NumberFormatException e) { System.out.println("Invalid ID."); }
        }
    }
    public static void main(String[] args) {
        while (true) {
            System.out.println("\n--- Library Management System ---");
            System.out.println("1. Add Book\n2. Display Books\n3. Search Book\n4. Issue Book\n5. Return Book\n6. Delete Book\n7. Exit");
            System.out.print("Enter choice: ");
            String choice = sc.nextLine();
            switch (choice) {
                case "1": {
                    int id = readId();
                    if (find(id) != null) { System.out.println("Duplicate ID."); break; }
                    System.out.print("Enter title: "); String title = sc.nextLine();
                    System.out.print("Enter author: "); String author = sc.nextLine();
                    books.add(new Book(id, title, author));
                    System.out.println("Book added."); break;
                }
                case "2":
                    if (books.isEmpty()) System.out.println("No books available.");
                    for (Book b : books) b.display();
                    break;
                case "3": case "4": case "5": case "6": {
                    Book b = find(readId());
                    if (b == null) { System.out.println("Book not found."); break; }
                    if (choice.equals("3")) b.display();
                    else if (choice.equals("4")) {
                        if (b.issued) System.out.println("Already issued.");
                        else { b.issued = true; System.out.println("Book issued."); }
                    } else if (choice.equals("5")) {
                        if (!b.issued) System.out.println("Not issued.");
                        else { b.issued = false; System.out.println("Book returned."); }
                    } else {
                        if (b.issued) System.out.println("Return book first.");
                        else { books.remove(b); System.out.println("Book deleted."); }
                    }
                    break;
                }
                case "7": sc.close(); System.out.println("Thank you!"); return;
                default: System.out.println("Invalid choice.");
            }
        }
    }
}
