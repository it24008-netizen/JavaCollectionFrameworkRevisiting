# java Collection framework Revisting.java
### java:
~~~
import java.util.*;

public class JavaCollectionFrameworkRevisiting {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        // 1️⃣ ArrayList Example
        List<String> fruits = new ArrayList<>();
        System.out.println("Enter 3 fruits for ArrayList:");
        for (int i = 0; i < 3; i++) {
            System.out.print("Fruit " + (i+1) + ": ");
            fruits.add(sc.nextLine());
        }
        System.out.println("ArrayList of fruits: " + fruits);

        // 2️⃣ HashSet Example (no duplicates)
        Set<Integer> numbers = new HashSet<>();
        System.out.println("\nEnter 5 numbers for HashSet (duplicates will be ignored):");
        for (int i = 0; i < 5; i++) {
            System.out.print("Number " + (i+1) + ": ");
            numbers.add(sc.nextInt());
        }
        System.out.println("HashSet of numbers: " + numbers);

        // 3️⃣ HashMap Example (key-value pair)
        sc.nextLine(); // buffer clear
        Map<String, Integer> studentMarks = new HashMap<>();
        System.out.println("\nEnter 3 student names and their marks for HashMap:");
        for (int i = 0; i < 3; i++) {
            System.out.print("Student name: ");
            String name = sc.nextLine();
            System.out.print("Marks: ");
            int marks = sc.nextInt();
            sc.nextLine(); // buffer clear
            studentMarks.put(name, marks);
        }
        System.out.println("HashMap of student marks: " + studentMarks);

        sc.close();
    }
}
~~~
