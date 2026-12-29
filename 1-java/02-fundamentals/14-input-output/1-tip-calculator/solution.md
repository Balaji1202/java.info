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

A sample run:

```
Bill amount: 1250
Tip %: 15
Tip: 187.50
Total: 1437.50
```

Reading whole lines with `nextLine()` and parsing them avoids the `nextInt`/`nextLine` trap from the article. `%.2f` rounds to two decimal places.
