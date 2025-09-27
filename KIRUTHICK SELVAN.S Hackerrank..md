# **HACKERRANK**







### **control-statement-java**







###### **Salary Computation 3**



###### 

###### import java.util.Scanner;

###### 

###### public class GrossSalary {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### &nbsp;       int basic = sc.nextInt();

###### &nbsp;       double hra, da, gross;

###### 

###### &nbsp;       if (basic < 15000) {

###### &nbsp;           hra = 0.15 \* basic;

###### &nbsp;           da = 0.90 \* basic;

###### &nbsp;       } else {

###### &nbsp;           hra = 5000;

###### &nbsp;           da = 0.98 \* basic;

###### &nbsp;       }

###### 

###### &nbsp;       gross = basic + hra + da;

###### &nbsp;       System.out.printf("%.2f", gross);

###### &nbsp;       sc.close();

###### &nbsp;   }

###### }

###### 

###### **Eligible for Placement 1**

###### 

###### import java.util.Scanner;

###### 

###### public class PlacementEligibility {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### &nbsp;       

###### &nbsp;       String name = sc.nextLine();

###### &nbsp;       int arrears = sc.nextInt();

###### &nbsp;       int cgpa = sc.nextInt();

###### &nbsp;       

###### &nbsp;       String status;

###### &nbsp;       if ((arrears == 1 \&\& cgpa > 70) || ((arrears == 1 || arrears == 2) \&\& cgpa > 75)) {

###### &nbsp;           status = "Eligible for Placement";

###### &nbsp;       } else {

###### &nbsp;           status = "Not Eligible for Placement";

###### &nbsp;       }

###### &nbsp;       

###### &nbsp;       System.out.println("Name of the Student:" + name);

###### &nbsp;       System.out.println(name + " is " + status);

###### &nbsp;       

###### &nbsp;       sc.close();

###### &nbsp;   }

###### }

###### 

###### **Account Balance 3**

###### 

###### import java.util.Scanner;

###### 

###### public class BankProcess {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### &nbsp;       

###### &nbsp;       int balance = sc.nextInt();

###### &nbsp;       int choice = sc.nextInt();

###### &nbsp;       

1. ###### &nbsp;       switch(choice) {

###### &nbsp;           case 1: // Deposit

###### &nbsp;               int depositAmount = sc.nextInt();

###### &nbsp;               balance += depositAmount;

###### &nbsp;               System.out.println(balance);

###### &nbsp;               break;

###### &nbsp;               

###### &nbsp;           case 2: // Withdraw

###### &nbsp;               int withdrawAmount = sc.nextInt();

###### &nbsp;               if (withdrawAmount > balance) {

###### &nbsp;                   System.out.println("Insufficient Balance");

###### &nbsp;               } else {

###### &nbsp;                   balance -= withdrawAmount;

###### &nbsp;                   System.out.println(balance);

###### &nbsp;               }

###### &nbsp;               break;

###### &nbsp;               

###### &nbsp;           default:

###### &nbsp;               System.out.println("Invalid Input");

###### &nbsp;       }

###### &nbsp;       

###### &nbsp;       sc.close();

###### &nbsp;   }

###### }

###### 

###### 

###### **Vowels or Consonants 1**

###### 

###### import java.util.Scanner;

###### 

###### public class VowelConsonant {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### &nbsp;       String input = sc.nextLine();

###### 

###### &nbsp;       if (input.length() == 1 \&\& Character.isLetter(input.charAt(0))) {

###### &nbsp;           char ch = input.charAt(0);

###### &nbsp;           char lower = Character.toLowerCase(ch);

###### 

###### &nbsp;           if (lower == 'a' || lower == 'e' || lower == 'i' || lower == 'o' || lower == 'u') {

###### &nbsp;               System.out.println("The Character " + ch + " is Vowel");

###### &nbsp;           } else {

###### &nbsp;               System.out.println("The Character " + ch + " is Consonant");

###### &nbsp;           }

###### &nbsp;       } else {

###### &nbsp;           System.out.println("Invalid Input");

###### &nbsp;       }

###### 

###### &nbsp;       sc.close();

###### &nbsp;   }

###### }

###### 

###### 

###### **Grading System 20**

###### 

###### import java.util.Scanner;

###### 

###### public class GradingSystem {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       String name = sc.nextLine();

###### &nbsp;       int\[] marks = new int\[5];

###### &nbsp;       int total = 0;

###### 

###### &nbsp;       for (int i = 0; i < 5; i++) {

###### &nbsp;           marks\[i] = sc.nextInt();

###### &nbsp;           total += marks\[i];

###### &nbsp;       }

###### 

###### &nbsp;       double average = total / 5.0;

###### &nbsp;       String grade;

###### 

###### &nbsp;       if (average == 100) grade = "S";

###### &nbsp;       else if (average >= 90) grade = "A";

###### &nbsp;       else if (average >= 80) grade = "B";

###### &nbsp;       else if (average >= 70) grade = "C";

###### &nbsp;       else if (average >= 60) grade = "D";

###### &nbsp;       else if (average >= 50) grade = "E";

###### &nbsp;       else grade = "Fail";

###### 

###### &nbsp;       System.out.println("Name of the Student:" + name);

###### &nbsp;       System.out.println("Total Mark:" + total);

###### &nbsp;       System.out.println("Average Mark:" + average);

###### &nbsp;       System.out.println("Grade Mark:" + grade);

###### 

###### &nbsp;       sc.close();

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### **Weekday Name from Number 2**

###### 

###### import java.util.Scanner;

###### 

###### public class WeekdayName {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       // Input number

###### &nbsp;       int day = sc.nextInt();

###### 

###### &nbsp;       // Switch-case to display weekday

###### &nbsp;       switch (day) {

###### &nbsp;           case 1:

###### &nbsp;               System.out.println("Monday");

###### &nbsp;               break;

###### &nbsp;           case 2:

###### &nbsp;               System.out.println("Tuesday");

###### &nbsp;               break;

###### &nbsp;           case 3:

###### &nbsp;               System.out.println("Wednesday");

###### &nbsp;               break;

###### &nbsp;           case 4:

###### &nbsp;               System.out.println("Thursday");

###### &nbsp;               break;

###### &nbsp;           case 5:

###### &nbsp;               System.out.println("Friday");

###### &nbsp;               break;

###### &nbsp;           case 6:

###### &nbsp;               System.out.println("Saturday");

###### &nbsp;               break;

###### &nbsp;           case 7:

###### &nbsp;               System.out.println("Sunday");

###### &nbsp;               break;

###### &nbsp;           default:

###### &nbsp;               System.out.println("Enter a valid Input");

###### &nbsp;       }

###### 

###### &nbsp;       sc.close();

###### &nbsp;   }

###### }

###### 

###### 

###### **Largest of Three Numbers 12**

###### 

###### import java.util.Scanner;

###### public class LargestOfThree {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### &nbsp;       int a = sc.nextInt();

###### &nbsp;       int b = sc.nextInt();

###### &nbsp;       int c = sc.nextInt();

###### &nbsp;       if (a > b) {

###### &nbsp;           if (a > c) {

###### &nbsp;               System.out.println("a is largest then b and c");

###### &nbsp;           } else {

###### &nbsp;               System.out.println("c is largest then a and b");

###### &nbsp;           }

###### &nbsp;       } else {

###### &nbsp;           if (b > c) {

###### &nbsp;               System.out.println("b is largest then a and c");

###### &nbsp;           } else {

###### &nbsp;               System.out.println("c is largest then a and b");

###### &nbsp;           }

###### &nbsp;       }

###### &nbsp;   }

###### }

###### 

###### 

###### **Arithmetic Calculation-case 1**

###### 

###### import java.util.Scanner;

###### 

###### public class SimpleCalculator {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       // Input: two integers and an operator

###### &nbsp;       int num1 = sc.nextInt();

###### &nbsp;       int num2 = sc.nextInt();

###### &nbsp;       char operator = sc.next().charAt(0);

###### 

###### &nbsp;       double result;

###### 

###### &nbsp;       switch (operator) {

###### &nbsp;           case '+':

###### &nbsp;               result = num1 + num2;

###### &nbsp;               System.out.println("Addition of two number is " + result);

###### &nbsp;               break;

###### &nbsp;           case '-':

###### &nbsp;               result = num1 - num2;

###### &nbsp;               System.out.println("Subtraction of two number is " + result);

###### &nbsp;               break;

###### &nbsp;           case '\*':

###### &nbsp;               result = num1 \* num2;

###### &nbsp;               System.out.println("Multiplication of two number is " + result);

###### &nbsp;               break;

###### &nbsp;           case '/':

###### &nbsp;               if (num2 != 0) {

###### &nbsp;                   result = (double) num1 / num2;

###### &nbsp;                   System.out.println("Division of two number is " + result);

###### &nbsp;               } else {

###### &nbsp;                   System.out.println("Division by zero is not allowed");

###### &nbsp;               }

###### &nbsp;               break;

###### &nbsp;           case '%':

###### &nbsp;               if (num2 != 0) {

###### &nbsp;                   result = num1 % num2;

###### &nbsp;                   System.out.println("Modulo of two number is " + result);

###### &nbsp;               } else {

###### &nbsp;                   System.out.println("Modulo by zero is not allowed");

###### &nbsp;               }

###### &nbsp;               break;

###### &nbsp;           default:

###### &nbsp;               System.out.println("Invalid Input");

###### &nbsp;}

###### 

###### &nbsp;       sc.close();

###### &nbsp;   }

###### }

###### 

###### 

###### **Check Number is Positive, Negative, or Zero**

###### 

###### import java.util.Scanner;

###### 

###### public class NumberCheck {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       // Input integer

###### &nbsp;       int num = sc.nextInt();

###### 

###### &nbsp;       // Determine and print result

###### &nbsp;       if (num > 0) {

###### 

###### 

###### &nbsp;           System.out.println("positive");

###### &nbsp;       } else if (num < 0) {

###### &nbsp;           System.out.println("negative");

###### &nbsp;       } else {

###### &nbsp;           System.out.println("zero");

###### &nbsp;       }

###### 

###### &nbsp;   }

###### }

###### 

###### **Check if given number is palindrome**

###### 

###### import java.util.Scanner;

###### 

###### public class ThreeDigitPalindrome {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       // Input

###### &nbsp;       int num = sc.nextInt();

###### 

###### &nbsp;       // Check if 3-digit number

###### &nbsp;       if (num < 100 || num > 999) {

###### &nbsp;           System.out.println("Invalid Input");

###### &nbsp;       } else {

###### &nbsp;           // Find reverse of number

###### &nbsp;           int original = num;

###### &nbsp;           int reversed = 0;

###### 

###### &nbsp;           while (num != 0) {

###### &nbsp;               int digit = num % 10;

###### &nbsp;               reversed = reversed \* 10 + digit;

###### &nbsp;               num /= 10;

###### &nbsp;           }

###### 

###### &nbsp;           // Check palindrome

###### &nbsp;           if (original == reversed) {

###### &nbsp;               System.out.println("palindrome");

###### &nbsp;           } else {

###### &nbsp;               System.out.println("not palindrome");

###### &nbsp;           }

###### &nbsp;       }

###### 

###### &nbsp;       sc.close();

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### 

###### 

### 

### **looping-statement-java**

###### 

###### 

###### **Harshad number 22**

###### 

###### import java.util.Scanner;

###### 

###### public class HarshadNumber {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       // Read input

###### &nbsp;       int num = sc.nextInt();

###### &nbsp;       int sumOfDigits = 0;

###### &nbsp;       int temp = num;

###### 

###### &nbsp;       // Calculate sum of digits

###### &nbsp;       while (temp != 0) {

###### &nbsp;           sumOfDigits += temp % 10;

###### &nbsp;           temp /= 10;

###### &nbsp;       }

###### 

###### &nbsp;       // Check divisibility

###### &nbsp;       if (num % sumOfDigits == 0) {

###### &nbsp;           System.out.println("Harshad Number");

###### &nbsp;       } else {

###### &nbsp;           System.out.println("Not Harshad Number");

###### &nbsp;       }

###### 

###### &nbsp;       sc.close();

###### &nbsp;   }

###### }

###### 

###### 

###### **Abundant number 11**

###### 

###### import java.util.Scanner;

###### 

###### public class AbundantNumber {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       // Read input

###### &nbsp;       int num = sc.nextInt();

###### &nbsp;       int sumOfDivisors = 0;

###### 

###### &nbsp;       // Calculate sum of proper divisors

###### &nbsp;       for (int i = 1; i <= num / 2; i++) {

###### &nbsp;           if (num % i == 0) {

###### &nbsp;               sumOfDivisors += i;

###### &nbsp;           }

###### &nbsp;       }

###### 

###### &nbsp;       // Check if sum of divisors is greater than the number

###### &nbsp;       if (sumOfDivisors > num) {

###### &nbsp;           System.out.println("Abundant Number");

###### &nbsp;       } else {

###### &nbsp;           System.out.println("Not Abundant Number");

###### &nbsp;       }

###### 

###### &nbsp;       sc.close();

###### &nbsp;   }

###### }

###### 

###### 

###### **SUM OF DIGIT 10**

###### 

###### import java.util.Scanner;

###### 

###### public class SumOfDigits {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       // Read input

###### &nbsp;       int num = sc.nextInt();

###### 

###### &nbsp;       // Check if number has more than 2 digits

###### &nbsp;       if (num < 100) {

###### &nbsp;           System.out.println("Invalid Input");

###### &nbsp;       } else {

###### &nbsp;           int sum = 0;

###### &nbsp;           int temp = num;

###### 

###### &nbsp;           // Calculate sum of digits

###### &nbsp;           while (temp != 0) {

###### &nbsp;               sum += temp % 10;

###### &nbsp;               temp /= 10;

###### &nbsp;           }

###### 

###### &nbsp;           System.out.println("Sum of digit is " + sum);

###### &nbsp;       }

###### 

###### &nbsp;       sc.close();

###### &nbsp;   }

###### }

###### 

###### 

###### **Fibonacci series 144**

###### 

###### import java.util.Scanner;

###### 

###### public class FibonacciRangeSum {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       // Read the range values

###### &nbsp;       int n = sc.nextInt();

###### &nbsp;       int m = sc.nextInt();

###### 

###### &nbsp;       // Check constraints

###### &nbsp;       if (n < 1 || n > 20 || m < 1 || m > 20 || n > m) {

###### &nbsp;           System.out.println("Invalid Input");

###### &nbsp;       } else {

###### &nbsp;           int a = 0, b = 1;

###### &nbsp;           int sum = 0;

###### 

###### &nbsp;           // Generate Fibonacci numbers and calculate sum in range

###### &nbsp;           for (int i = 1; i <= m; i++) {

###### &nbsp;               int fib = (i == 1) ? a : (i == 2) ? b : a + b;

###### &nbsp;               if (i > 2) {

###### &nbsp;                   a = b;

###### &nbsp;                   b = fib;

###### &nbsp;               }

###### 

###### &nbsp;               // Add to sum if within range

###### &nbsp;               if (i >= n \&\& i <= m) {

###### &nbsp;                   sum += fib;

###### &nbsp;               }

###### &nbsp;           }

###### 

###### &nbsp;           System.out.println("The Sum of Fibonacci value is " + (double)sum);

###### &nbsp;       }

###### 

###### &nbsp;       sc.close();

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### **Multiplication table 79**

###### 

###### import java.util.Scanner;

###### 

###### public class MultiplicationTable {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       // Read input

###### &nbsp;       int n = sc.nextInt();

###### 

###### &nbsp;       // Check constraints

###### &nbsp;       if (n < 1 || n > 9) {

###### &nbsp;           System.out.println("Invalid Input");

###### &nbsp;       } else {

###### &nbsp;           // Print multiplication table

###### &nbsp;           for (int i = 1; i <= n; i++) {

###### &nbsp;               System.out.println(n + " x " + i + " = " + (n \* i));

###### &nbsp;           }

###### &nbsp;       }

###### 

###### &nbsp;       sc.close();

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### **sum of even number 1**

###### 

###### import java.util.Scanner;

###### 

###### public class SumOfEvenNumbers {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       // Read the range values

###### &nbsp;       int n = sc.nextInt();

###### &nbsp;       int m = sc.nextInt();

###### 

###### &nbsp;       // Check constraints

###### &nbsp;       if (n <= 0 || n >= 30 || m <= 0 || m >= 30 || n > m) {

###### &nbsp;           System.out.println("Invalid Input");

###### &nbsp;       } else {

###### &nbsp;           int sum = 0;

###### 

###### &nbsp;           // Loop through the range and add even numbers

###### &nbsp;           for (int i = n; i <= m; i++) {

###### &nbsp;               if (i % 2 == 0) {

###### &nbsp;                   sum += i;

###### &nbsp;               }

###### &nbsp;           }

###### 

###### &nbsp;           System.out.println(sum);

###### &nbsp;       }

###### 

###### &nbsp;       sc.close();

###### &nbsp;   }

###### }

###### 

###### 

###### **Armstrong number or not 13**

###### 

###### import java.util.Scanner;

###### 

###### public class ArmstrongNumber {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       // Read input

###### &nbsp;       int num = sc.nextInt();

###### 

###### &nbsp;       // Check if input is a 3-digit number

###### &nbsp;       if (num < 100 || num > 999) {

###### &nbsp;           System.out.println("No");

###### &nbsp;       } else {

###### &nbsp;           int originalNum = num;

###### &nbsp;           int sum = 0;

###### 

###### &nbsp;           // Calculate sum of cubes of digits

###### &nbsp;           while (num != 0) {

###### &nbsp;               int digit = num % 10;

###### &nbsp;               sum += digit \* digit \* digit;

###### &nbsp;               num /= 10;

###### &nbsp;           }

###### 

###### &nbsp;           // Compare sum with the original number

###### &nbsp;           if (sum == originalNum) {

###### &nbsp;               System.out.println("Yes");

###### &nbsp;           } else {

###### &nbsp;               System.out.println("No");

###### &nbsp;           }

###### &nbsp;       }

###### 

###### &nbsp;       sc.close();

###### &nbsp;   }

###### }

###### 

###### 

###### **swap 2 digit number**

###### 

###### import java.util.Scanner;

###### 

###### public class SwapFirstTwoDigits {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       // Read input as string to handle digits dynamically

###### &nbsp;       String input = sc.next();

###### &nbsp;       sc.close();

###### 

###### &nbsp;       // Check if the number has at least 2 digits

###### &nbsp;       if (input.length() < 2) {

###### &nbsp;           return; // print nothing

###### &nbsp;       }

###### 

###### &nbsp;       // Take the first two digits

###### &nbsp;       char firstDigit = input.charAt(0);

###### &nbsp;       char secondDigit = input.charAt(1);

###### 

###### &nbsp;       // Swap and print

###### &nbsp;       System.out.println("" + secondDigit + firstDigit);

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### **Reverse a Number Using Loop 1**

###### 

###### import java.util.Scanner;

###### 

###### public class ReverseNumber {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       // Read input

###### &nbsp;       long num = sc.nextLong();

###### &nbsp;       sc.close();

###### 

###### &nbsp;       // Check constraints: must be positive and <= 1,000,000,000

###### &nbsp;       if (num <= 0 || num > 1000000000) {

###### &nbsp;           System.out.println("Invalid Input");

###### &nbsp;       } else {

###### &nbsp;           long reversed = 0;

###### &nbsp;           long temp = num;

###### 

###### &nbsp;           // Reverse the number using a loop

###### &nbsp;           while (temp != 0) {

###### &nbsp;               long digit = temp % 10;

###### &nbsp;               reversed = reversed \* 10 + digit;

###### &nbsp;               temp /= 10;

###### &nbsp;           }

###### 

###### &nbsp;           System.out.println(reversed);

###### &nbsp;       }

###### &nbsp;   }

###### }

###### 

###### 

###### **Collatz Sequence 7**

###### 

###### import java.util.Scanner;

###### 

###### public class CollatzSequence {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       System.out.println("Enter a number");

###### &nbsp;       int n = sc.nextInt();

###### &nbsp;       sc.close();

###### 

###### &nbsp;       if (n <= 0) {

###### &nbsp;           System.out.println("Invalid Input");

###### &nbsp;           return;

###### &nbsp;       }

###### 

###### &nbsp;       int count = 0;

###### &nbsp;       int num = n;

###### 

###### &nbsp;       // Print the sequence

###### &nbsp;       while (num != 1) {

###### &nbsp;           System.out.println(num);

###### &nbsp;           if (num % 2 == 0) {

###### &nbsp;               num = num / 2;

###### &nbsp;           } else {

###### &nbsp;               num = 3 \* num + 1;

###### &nbsp;           }

###### &nbsp;           count++;

###### &nbsp;       }

###### 

###### &nbsp;       System.out.println(num); // Print the last number 1

###### &nbsp;       System.out.println("count:" + count);

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### 

###### 

### 

### **array-statement-java**

###### 

###### **Youngest-oldest 1**

###### 

###### import java.util.\*;

###### 

###### public class Main {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       int n = sc.nextInt();

###### &nbsp;       if (n < 0) {

###### &nbsp;           System.out.println("Invalid Input");

###### &nbsp;           return;

###### &nbsp;       }

###### 

###### &nbsp;       int\[] ages = new int\[n];

###### &nbsp;       for (int i = 0; i < n; i++) {

###### &nbsp;           ages\[i] = sc.nextInt();

###### &nbsp;           if (ages\[i] < 0) {

###### &nbsp;               System.out.println("Invalid Input");

###### &nbsp;               return;

###### &nbsp;           }

###### &nbsp;       }

###### 

###### &nbsp;       int youngest = ages\[0], oldest = ages\[0];

###### &nbsp;       for (int age : ages) {

###### &nbsp;           if (age < youngest) youngest = age;

###### &nbsp;           if (age > oldest) oldest = age;

###### &nbsp;       }

###### 

###### &nbsp;       System.out.println("Youngest=" + youngest);

###### &nbsp;       System.out.println("Oldest=" + oldest);

###### &nbsp;   }

###### }

###### 

###### 

###### **Array 176**

###### 

###### import java.util.\*;

###### 

###### public class Main {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       int n = sc.nextInt();

###### &nbsp;       int\[] doors = new int\[n];

###### &nbsp;       for (int i = 0; i < n; i++) {

###### &nbsp;           doors\[i] = sc.nextInt();

###### &nbsp;       }

###### 

###### &nbsp;       int friendHome = sc.nextInt();

###### &nbsp;       int index = -1;

###### 

###### &nbsp;       for (int i = 0; i < n; i++) {

###### &nbsp;           if (doors\[i] == friendHome) {

###### &nbsp;               index = i;

###### &nbsp;               break;

###### &nbsp;           }

###### &nbsp;       }

###### 

###### &nbsp;       if (index != -1) {

###### &nbsp;           System.out.printf("Door Number is %03d-DN", index);

###### &nbsp;       } else {

###### &nbsp;           System.out.println("-1");

###### &nbsp;       }

###### &nbsp;   }

###### }

###### 

###### 

###### **Difference of the character 1**

###### 

###### s = input().strip()

###### 

###### count\_star = s.count('\*')

###### count\_hash = s.count('#')

###### 

###### diff = count\_star - count\_hash

###### 

###### \# If equal

###### if diff == 0:

###### &nbsp;   print(0)

###### else:

###### &nbsp;   # Check if difference is odd or even

###### &nbsp;   if abs(diff) % 2 == 0:

###### &nbsp;       print(f"The Difference of the character in the given string: {abs(diff):02d}")

###### &nbsp;   else:

###### &nbsp;       print(f"The Difference of the character in the given string: {abs(diff):03d}")

###### 

###### **Count the Positive and Negative Integer Number 1**

###### 

###### import java.util.Scanner;

###### 

###### public class Main {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       int n = sc.nextInt();   // number of elements

###### &nbsp;       int positives = 0, negatives = 0;

###### 

###### &nbsp;       for (int i = 0; i < n; i++) {

###### &nbsp;           int num = sc.nextInt();

###### &nbsp;           if (num > 0) {

###### &nbsp;               positives++;

###### &nbsp;           } else if (num < 0) {

###### &nbsp;               negatives++;

###### &nbsp;           }

###### &nbsp;           // If zero appears, ignore (not counted as pos/neg)

###### &nbsp;       }

###### 

###### &nbsp;       System.out.printf("Count of Positive Integer is %.2f%n", (double)positives);

###### &nbsp;       System.out.printf("Count of Negative Integer is %.2f%n", (double)negatives);

###### &nbsp;   }

###### }

###### 

###### 

###### **ARRAY MEAN 4**

###### 

###### import java.util.Scanner;

###### 

###### public class Main {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       int n = sc.nextInt();  // number of elements

###### &nbsp;       double sum = 0;

###### 

###### &nbsp;       for (int i = 0; i < n; i++) {

###### &nbsp;           sum += sc.nextInt();

###### &nbsp;       }

###### 

###### &nbsp;       double mean = sum / n;

###### &nbsp;       System.out.printf("Array Mean Value is %.2f%n", mean);

###### &nbsp;   }

###### }

###### 

###### 

###### **Count distinct elements 8**

###### 

###### import java.util.\*;

###### 

###### public class Main {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       int n = sc.nextInt(); // size of array

###### &nbsp;       int\[] arr = new int\[n];

###### 

###### &nbsp;       for (int i = 0; i < n; i++) {

###### &nbsp;           arr\[i] = sc.nextInt();

###### &nbsp;       }

###### 

###### &nbsp;       // Using HashSet to store unique elements

###### &nbsp;       Set<Integer> distinctElements = new HashSet<>();

###### &nbsp;       for (int num : arr) {

###### &nbsp;           distinctElements.add(num);

###### &nbsp;       }

###### 

###### &nbsp;       System.out.println("There are " + distinctElements.size() + " distinct elements in the array.");

###### &nbsp;   }

###### }

###### 

###### 

###### **Search an Element 7**

###### 

###### 

###### import java.util.Scanner;

###### 

###### public class Main {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       int n = sc.nextInt(); // size of the array

###### &nbsp;       int\[] arr = new int\[n];

###### 

###### &nbsp;       // Read array elements

###### &nbsp;       for (int i = 0; i < n; i++) {

###### &nbsp;           arr\[i] = sc.nextInt();

###### &nbsp;       }

###### 

###### &nbsp;       int target = sc.nextInt(); // element to find

###### &nbsp;       boolean found = false;

###### 

###### &nbsp;       // Search for the element

###### &nbsp;       for (int num : arr) {

###### &nbsp;           if (num == target) {

###### &nbsp;               found = true;

###### &nbsp;               break;

###### &nbsp;           }

###### &nbsp;       }

###### 

###### &nbsp;       if (found) {

###### &nbsp;           System.out.println(target + " is presented in an array.");

###### &nbsp;       } else {

###### &nbsp;           System.out.println(target + " is not presented in an array.");

###### &nbsp;       }

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### **Find K Largest Elements 1**

###### 

###### 

###### import java.util.Arrays;

###### import java.util.Scanner;

###### 

###### public class Main {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       int n = sc.nextInt(); // size of the array

###### &nbsp;       int\[] arr = new int\[n];

###### 

###### &nbsp;       for (int i = 0; i < n; i++) {

###### &nbsp;           arr\[i] = sc.nextInt();

###### &nbsp;       }

###### 

###### &nbsp;       int k = sc.nextInt(); // number of largest elements to find

###### 

###### &nbsp;       // Sort the array in ascending order

###### &nbsp;       Arrays.sort(arr);

###### 

###### &nbsp;       // Print sorted array

###### &nbsp;       System.out.print("The elements are in the order: ");

###### &nbsp;       for (int num : arr) {

###### &nbsp;           System.out.print(num + " ");

###### &nbsp;       }

###### &nbsp;       System.out.println();

###### 

###### &nbsp;       // Print k largest elements (from the end of sorted array)

###### &nbsp;       System.out.print("The Kth value is " + k + " and Largest elements are ");

###### &nbsp;       for (int i = n - 1; i >= n - k; i--) {

###### &nbsp;           System.out.print(arr\[i] + " ");

###### &nbsp;       }

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### **Sum of positive square 1**

###### 

###### 

###### 

###### import java.util.Scanner;

###### 

###### public class Main {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       int n = sc.nextInt(); // size of array

###### &nbsp;       int sum = 0;

###### 

###### &nbsp;       for (int i = 0; i < n; i++) {

###### &nbsp;           int num = sc.nextInt();

###### &nbsp;           if (num > 0) {

###### &nbsp;               sum += num \* num; // square and add

###### &nbsp;           }

###### &nbsp;       }

###### 

###### &nbsp;       System.out.println(sum);

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### **Second Array Max And Min 1**

###### 

###### 

###### import java.util.\*;

###### 

###### public class Main {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       int n = sc.nextInt(); // size of array

###### &nbsp;       int\[] arr = new int\[n];

###### 

###### &nbsp;       for (int i = 0; i < n; i++) {

###### &nbsp;           arr\[i] = sc.nextInt();

###### &nbsp;       }

###### 

###### &nbsp;       List<Integer> evenPos = new ArrayList<>();

###### &nbsp;       List<Integer> oddPos = new ArrayList<>();

###### 

###### &nbsp;       // Separate even and odd position elements

###### &nbsp;       for (int i = 0; i < n; i++) {

###### &nbsp;           if (i % 2 == 0) {

###### &nbsp;               evenPos.add(arr\[i]);

###### &nbsp;           } else {

###### &nbsp;               oddPos.add(arr\[i]);

###### &nbsp;           }

###### &nbsp;       }

###### 

###### &nbsp;       // Sort evenPos in descending order to get 2nd largest

###### &nbsp;       Collections.sort(evenPos, Collections.reverseOrder());

###### &nbsp;       int secondLargestEven = evenPos.get(1); // 2nd largest

###### 

###### &nbsp;       // Sort oddPos in ascending order to get 2nd smallest

###### &nbsp;       Collections.sort(oddPos);

###### &nbsp;       int secondSmallestOdd = oddPos.get(1); // 2nd smallest

###### 

###### &nbsp;       int sum = secondLargestEven + secondSmallestOdd;

###### &nbsp;       System.out.println("Sum=" + sum);

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### **Richest Customer Wealth 7**

###### 

###### import java.util.Scanner;

###### 

###### public class Main {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       int m = sc.nextInt(); // number of customers (rows)

###### &nbsp;       int n = sc.nextInt(); // number of banks (columns)

###### 

###### &nbsp;       int\[]\[] accounts = new int\[m]\[n];

###### 

###### &nbsp;       // Read the accounts

###### &nbsp;       for (int i = 0; i < m; i++) {

###### &nbsp;           for (int j = 0; j < n; j++) {

###### &nbsp;               accounts\[i]\[j] = sc.nextInt();

###### &nbsp;           }

###### &nbsp;       }

###### 

###### &nbsp;       int maxWealth = 0;

###### 

###### &nbsp;       // Calculate wealth of each customer

###### &nbsp;       for (int i = 0; i < m; i++) {

###### &nbsp;           int wealth = 0;

###### &nbsp;           for (int j = 0; j < n; j++) {

###### &nbsp;               wealth += accounts\[i]\[j];

###### &nbsp;           }

###### &nbsp;           if (wealth > maxWealth) {

###### &nbsp;               maxWealth = wealth;

###### &nbsp;           }

###### &nbsp;       }

###### 

###### &nbsp;       System.out.println("Richest Customer Wealth is " + maxWealth);

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### **Transpose Matrix 24**

###### 

###### 

###### import java.util.Scanner;

###### 

###### public class Main {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       int n = sc.nextInt(); // assuming a square matrix n x n

###### &nbsp;       int\[]\[] matrix = new int\[n]\[n];

###### 

###### &nbsp;       // Read matrix elements

###### &nbsp;       for (int i = 0; i < n; i++) {

###### &nbsp;           for (int j = 0; j < n; j++) {

###### &nbsp;               matrix\[i]\[j] = sc.nextInt();

###### &nbsp;           }

###### &nbsp;       }

###### 

###### &nbsp;       // Print original matrix

###### &nbsp;       System.out.println("Array elements are:");

###### &nbsp;       for (int i = 0; i < n; i++) {

###### &nbsp;           for (int j = 0; j < n; j++) {

###### &nbsp;               System.out.print(matrix\[i]\[j] + " ");

###### &nbsp;           }

###### &nbsp;           System.out.println();

###### &nbsp;       }

###### 

###### &nbsp;       // Print transpose

###### &nbsp;       System.out.println("Transpose matrix is:");

###### &nbsp;       for (int i = 0; i < n; i++) {

###### &nbsp;           for (int j = 0; j < n; j++) {

###### &nbsp;               System.out.print(matrix\[j]\[i] + " ");

###### &nbsp;           }

###### &nbsp;           System.out.println();

###### &nbsp;       }

###### &nbsp;   }

###### }

###### 

###### 

###### **MAXIMUM OF EACH COLUMN 1**





###### import java.util.Scanner;

###### 

###### public class Main {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       int rows = sc.nextInt();

###### &nbsp;       int cols = sc.nextInt();

###### 

###### &nbsp;       int\[]\[] matrix = new int\[rows]\[cols];

###### 

###### &nbsp;       // Read matrix elements

###### &nbsp;       for (int i = 0; i < rows; i++) {

###### &nbsp;           for (int j = 0; j < cols; j++) {

###### &nbsp;               matrix\[i]\[j] = sc.nextInt();

###### &nbsp;           }

###### &nbsp;       }

###### 

###### &nbsp;       // Find maximum in each column

###### &nbsp;       for (int j = 0; j < cols; j++) {

###### &nbsp;           int max = matrix\[0]\[j];

###### &nbsp;           for (int i = 1; i < rows; i++) {

###### &nbsp;               if (matrix\[i]\[j] > max) {

###### &nbsp;                   max = matrix\[i]\[j];

###### &nbsp;               }

###### &nbsp;           }

###### &nbsp;           System.out.println("Maximum value in column " + (j + 1) + " is " + max);

###### &nbsp;       }

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### 

###### 

###### 

###### 

###### 

### **string-statement-java**

###### 

###### **Reverse of String 2**





###### import java.util.Scanner;

###### 

###### public class ReverseString {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### &nbsp;       

###### &nbsp;       // Read the input string

###### &nbsp;       String input = sc.nextLine();

###### &nbsp;       

###### &nbsp;       // Use StringBuilder to reverse the string

###### &nbsp;       String reversed = new StringBuilder(input).reverse().toString();

###### &nbsp;       

###### &nbsp;       // Print the reversed string

###### &nbsp;       System.out.println(reversed);

###### &nbsp;       

###### &nbsp;       sc.close();

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### **Delete the blank space 1**

###### 

###### 

###### import java.util.Scanner;

###### 

###### public class RemoveSpaces {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### &nbsp;       

###### &nbsp;       // Read the input string

###### &nbsp;       String input = sc.nextLine();

###### &nbsp;       

###### &nbsp;       // Remove all spaces from the string

###### &nbsp;       String result = input.replace(" ", "");

###### &nbsp;       

###### &nbsp;       // Print the string without spaces

###### &nbsp;       System.out.println(result);

###### &nbsp;       

###### &nbsp;       sc.close();

###### &nbsp;   }

###### }

###### 

###### 

###### **Delete the vowels 1**

###### 

###### import java.util.Scanner;

###### 

###### public class RemoveVowels {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### &nbsp;       

###### &nbsp;       // Input

###### &nbsp;       String s = sc.nextLine();

###### &nbsp;       

###### &nbsp;       // Define vowels

###### &nbsp;       String vowels = "aeiouAEIOU";

###### &nbsp;       

###### &nbsp;       // Build result

###### &nbsp;       StringBuilder result = new StringBuilder();

###### &nbsp;       for (char ch : s.toCharArray()) {

###### &nbsp;           if (vowels.indexOf(ch) == -1) { // if not a vowel

###### &nbsp;               result.append(ch);

###### &nbsp;           }

###### &nbsp;       }

###### &nbsp;       

###### &nbsp;       // Output

###### &nbsp;       System.out.println(result.toString());

###### &nbsp;       

###### &nbsp;       sc.close();

###### &nbsp;   }

###### }

###### 

###### 

###### **Concatenate the string 1**

###### 

###### 

###### import java.util.Scanner;

###### 

###### public class Main {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       // Read two strings

###### &nbsp;       String str1 = sc.nextLine();

###### &nbsp;       String str2 = sc.nextLine();

###### 

###### &nbsp;       // Concatenate and print

###### &nbsp;       String result = str1 + str2;

###### &nbsp;       System.out.println(result);

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### **Count the vowels 7**

###### 

###### 

###### import java.util.Scanner;

###### 

###### public class Main {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### &nbsp;       String str = sc.nextLine().toLowerCase(); // convert to lowercase for easy comparison

###### 

###### &nbsp;       int count = 0;

###### 

###### &nbsp;       for (int i = 0; i < str.length(); i++) {

###### &nbsp;           char ch = str.charAt(i);

###### &nbsp;           if (ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u') {

###### &nbsp;               count++;

###### &nbsp;           }

###### &nbsp;       }

###### 

###### &nbsp;       System.out.println(count);

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### **Count each character in the string 1**

###### 

###### 

###### import java.util.\*;

###### 

###### public class Main {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### &nbsp;       String str = sc.nextLine();

###### 

###### &nbsp;       LinkedHashMap<Character, Integer> countMap = new LinkedHashMap<>();

###### 

###### &nbsp;       // Count frequency of each character

###### &nbsp;       for (int i = 0; i < str.length(); i++) {

###### &nbsp;           char ch = str.charAt(i);

###### &nbsp;           countMap.put(ch, countMap.getOrDefault(ch, 0) + 1);

###### &nbsp;       }

###### 

###### &nbsp;       // Print the counts

###### &nbsp;       for (Map.Entry<Character, Integer> entry : countMap.entrySet()) {

###### &nbsp;           System.out.println(entry.getKey() + "   " + entry.getValue());

###### &nbsp;       }

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### **Count vowels, consonants, digits, special characters**

###### 

###### import java.util.Scanner;

###### public class CountCharacters {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### &nbsp;       String str = sc.nextLine();

###### &nbsp;       int vowels = 0, consonants = 0, digits = 0, special = 0;

###### &nbsp;       str = str.toLowerCase();

###### &nbsp;       for (int i = 0; i < str.length(); i++) {

###### &nbsp;           char ch = str.charAt(i);

###### &nbsp;           if (ch >= 'a' \&\& ch <= 'z') {

###### &nbsp;               if ("aeiou".indexOf(ch) != -1) {

###### &nbsp;                   vowels++;

###### &nbsp;               } else {

###### &nbsp;                   consonants++;

###### &nbsp;               }

###### &nbsp;           } else if (ch >= '0' \&\& ch <= '9') {

###### &nbsp;               digits++;

###### &nbsp;           } else {

###### &nbsp;               special++;

###### &nbsp;           }

###### &nbsp;       }

###### &nbsp;       System.out.println("vowels:" + vowels);

###### &nbsp;       System.out.println("consonants:" + consonants);

###### &nbsp;       System.out.println("digits:" + digits);

###### &nbsp;       System.out.println("special characters:" + special);

###### &nbsp;   }

###### }

###### 

###### 

###### **Check if string contains only digits 2**

###### 

###### 

###### import java.util.Scanner;

###### 

###### public class Main {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### &nbsp;       String str = sc.nextLine();

###### 

###### &nbsp;       // Check if the string contains only digits

###### &nbsp;       if (str.matches("\\\\d+")) { // \\d+ means one or more digits

###### &nbsp;           System.out.println("only digits");

###### &nbsp;       } else {

###### &nbsp;           System.out.println("no");

###### &nbsp;       }

###### &nbsp;   }

###### }

###### 

###### 

###### **String anagram 6**

###### 

###### 

###### import java.util.Arrays;

###### import java.util.Scanner;

###### 

###### public class Main {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### 

###### &nbsp;       String str1 = sc.nextLine().toLowerCase();

###### &nbsp;       String str2 = sc.nextLine().toLowerCase();

###### 

###### &nbsp;       // If lengths are different, they cannot be anagrams

###### &nbsp;       if (str1.length() != str2.length()) {

###### &nbsp;           System.out.println("The given strings are not an anagram");

###### &nbsp;           return;

###### &nbsp;       }

###### 

###### &nbsp;       // Convert to char array and sort

###### &nbsp;       char\[] arr1 = str1.toCharArray();

###### &nbsp;       char\[] arr2 = str2.toCharArray();

###### 

###### &nbsp;       Arrays.sort(arr1);

###### &nbsp;       Arrays.sort(arr2);

###### 

###### &nbsp;       // Compare sorted arrays

###### &nbsp;       if (Arrays.equals(arr1, arr2)) {

###### &nbsp;           System.out.println("The given strings are an anagram");

###### &nbsp;       } else {

###### &nbsp;           System.out.println("The given strings are not an anagram");

###### &nbsp;       }

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### **Alternating Code 3**

###### 

###### 

###### import java.util.\*;

###### 

###### public class Main {

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### &nbsp;       String s = sc.nextLine();

###### 

###### &nbsp;       Set<Character> uniqueChars = new HashSet<>();

###### &nbsp;       for (char ch : s.toCharArray()) {

###### &nbsp;           uniqueChars.add(ch);

###### &nbsp;       }

###### 

###### &nbsp;       // If not exactly 2 unique letters, it's NO

###### &nbsp;       if (uniqueChars.size() != 2) {

###### &nbsp;           System.out.println("No");

###### &nbsp;           return;

###### &nbsp;       }

###### 

###### &nbsp;       // Check for alternating pattern

###### &nbsp;       char first = s.charAt(0);

###### &nbsp;       char second = '\\0';

###### &nbsp;       for (char ch : uniqueChars) {

###### &nbsp;           if (ch != first) {

###### &nbsp;               second = ch;

###### &nbsp;               break;

###### &nbsp;           }

###### &nbsp;       }

###### 

###### &nbsp;       boolean isAlternating = true;

###### &nbsp;       for (int i = 0; i < s.length(); i++) {

###### &nbsp;           char expected = (i % 2 == 0) ? first : second;

###### &nbsp;           if (s.charAt(i) != expected) {

###### &nbsp;               isAlternating = false;

###### &nbsp;               break;

###### &nbsp;           }

###### &nbsp;       }

###### 

###### &nbsp;       System.out.println(isAlternating ? "Yes" : "No");

###### &nbsp;   }

###### }

###### 

###### **Recursion-Natural Numbers 1**

###### 

###### 

###### import java.util.Scanner;

###### 

###### public class Main {

###### 

###### &nbsp;   // Recursive function to print numbers from 1 to n

###### &nbsp;   public static void printNumbers(int n) {

###### &nbsp;       if (n == 0) return; // base case

###### &nbsp;       printNumbers(n - 1); // recursive call

###### &nbsp;       System.out.print(n + " "); // print after recursive call

###### &nbsp;   }

###### 

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### &nbsp;       int n = sc.nextInt();

###### 

###### &nbsp;       if (n < 1 || n > 50) {

###### &nbsp;           System.out.println("Enter a Valid Input!!!!!!!!!!!!!!!!!!!!!!!!");

###### &nbsp;       } else {

###### &nbsp;           System.out.println("The first " + n + " Natural Numbers are:");

###### &nbsp;           printNumbers(n);

###### &nbsp;       }

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### **Recursion-Sum of Numbers 1**

###### 

###### import java.util.Scanner;

###### 

###### public class Main {

###### 

###### &nbsp;   // Recursive function to calculate sum from 1 to n

###### &nbsp;   public static int sumNumbers(int n) {

###### &nbsp;       if (n == 0) return 0; // base case

###### &nbsp;       return n + sumNumbers(n - 1); // recursive call

###### &nbsp;   }

###### 

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### &nbsp;       int n = sc.nextInt();

###### 

###### &nbsp;       if (n < 1 || n > 50) {

###### &nbsp;           System.out.println("Enter a Valid Input!!!!!!!!!!!!!!!!!!");

###### &nbsp;       } else {

###### &nbsp;           int sum = sumNumbers(n);

###### &nbsp;           // Format output with leading zeros (4 digits)

###### &nbsp;           System.out.printf("The sum of numbers from 1 to %d : %04d\\n", n, sum);

###### &nbsp;       }

###### &nbsp;   }

###### }

###### 

###### 

###### **Recursion-Sum of Digits 2**

###### 

###### import java.util.Scanner;

###### 

###### public class Main {

###### 

###### &nbsp;   // Recursive function to calculate sum of digits

###### &nbsp;   public static int sumOfDigits(int n) {

###### &nbsp;       if (n == 0) return 0; // base case

###### &nbsp;       return (n % 10) + sumOfDigits(n / 10); // sum last digit + sum of remaining digits

###### &nbsp;   }

###### 

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### &nbsp;       int n = sc.nextInt();

###### 

###### &nbsp;       if (n < 0 || n >= 1000) {

###### &nbsp;           System.out.println("Enter a Valid Input!!!!!!!");

###### &nbsp;       } else {

###### &nbsp;           int sum = sumOfDigits(n);

###### &nbsp;           // Print sum with 4 digits, padded with leading zeros

###### &nbsp;           System.out.printf("Sum of Digit:%04d\\n", sum);

###### &nbsp;       }

###### &nbsp;   }

###### }

###### 

###### 

###### **Recursion-Count the digits 1**

###### 

###### import java.util.Scanner;

###### 

###### public class Main {

###### 

###### &nbsp;   // Recursive function to count digits

###### &nbsp;   public static int countDigits(int n) {

###### &nbsp;       if (n == 0) return 0; // base case

###### &nbsp;       return 1 + countDigits(n / 10); // count current digit + remaining digits

###### &nbsp;   }

###### 

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### &nbsp;       int n = sc.nextInt();

###### 

###### &nbsp;       if (n == 0) {

###### &nbsp;           System.out.println("The Count the digits: 1");

###### &nbsp;       } else {

###### &nbsp;           int count = countDigits(Math.abs(n)); // handle negative numbers

###### &nbsp;           System.out.println("The Count the digits: " + count);

###### &nbsp;       }

###### &nbsp;   }

###### }

###### 

###### 

###### **Armstrong number or not 14**

###### 

###### import java.util.Scanner;

###### 

###### public class Main {

###### 

###### &nbsp;   // Static method to check Armstrong number

###### &nbsp;   public static boolean isArmstrong(int n) {

###### &nbsp;       int original = n;

###### &nbsp;       int sum = 0;

###### &nbsp;       int digits = String.valueOf(n).length();

###### 

###### &nbsp;       while (n > 0) {

###### &nbsp;           int digit = n % 10;

###### &nbsp;           sum += Math.pow(digit, digits);

###### &nbsp;           n /= 10;

###### &nbsp;       }

###### 

###### &nbsp;       return sum == original;

###### &nbsp;   }

###### 

###### &nbsp;   public static void main(String\[] args) {

###### &nbsp;       Scanner sc = new Scanner(System.in);

###### &nbsp;       int n = sc.nextInt();

###### 

###### &nbsp;       // Validate input

###### &nbsp;       if (n < 0 || n >= 100000) {

###### &nbsp;           System.out.println("Invalid Input");

###### &nbsp;       } else {

###### &nbsp;           if (isArmstrong(n)) {

###### &nbsp;               System.out.println("yes");

###### &nbsp;           } else {

###### &nbsp;               System.out.println("no");

###### &nbsp;           }

###### &nbsp;       }

###### &nbsp;   }

###### }

###### 

###### 

###### 

###### 

###### 

###### 

###### 

###### 

###### 

