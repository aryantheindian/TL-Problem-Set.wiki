Submitted by:  Satyajit Das
Consulting Firm:
Contact Info: 608-358-9472/ aryantheindian@hotmail.com

1.	Given the following class, write 3 methods that can be used to return an array that has no duplicates.

Comment: Created Program1.Java, Program2.Java and Program3.Java.

2.	You should define a method signature that you feel is appropriate to the problem.

Comment: Appropriate method with signature has been provided.

3.	We would prefer to see three implementations (one that should take into consideration #4 below) and an explanation of what use-cases are suitable to each implementation 

Comment: All the three program has been designed to return result as per #4. 

4.	What if we need to retain the original order?

Comment: Implemented.

5.	What are the positives and negatives of your solution?
a.	Can you implement it another way so as to avoid the negatives?

Comment:

1.	Program1.java is a generic code if you do not consider performance as we are using two loops to eliminate the dups.
2.	Program2.Java has two for loops to eliminate the dups, which can be improved as done in Program4.Java
3.	Program3.Java is the most optimized solution from rest of the codes.


6.	Your solution should be testable and “production ready.”

7.	Your solution should be posted to a public github repo that SEI can clone.

public class DeDup {

    public int[] randomIntegers = {1,2,34,34,25,1,45,3,26,85,4,34,86,25,43,2,1,10000,11,16,19,1,18,4,9,3,
                                   20,17,8,15,6,2,5,10,14,12,13,7,8,9,1,2,15,12,18,10,14,20,17,16,3,6,19,
                                   13,5,11,4,7,19,16,5,9,12,3,20,7,15,17,10,6,1,8,18,4,14,13,2,11};   

    public static void main(String [] args) {

    }
}


