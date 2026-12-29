```java
import java.util.Scanner;

public class Tip {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        System.out.print("Bill amount: ");
        double bill = Double.parseDouble(in.nextLine().strip());
        System.out.print("Tip %: ");
        double percent = Double.parseDouble(in.nextLine().strip());

        double tip = bill * percent / 100;
        System.out.printf("Tip: %.2f%nTotal: %.2f%n", tip, bill + tip);
    }
}
```
