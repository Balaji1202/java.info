```java
import java.util.List;

public class Main {
    static abstract class Employee {
        private final String name;
        Employee(String name) { this.name = name; }
        public String getName() { return name; }
        public abstract double monthlyPay();
    }

    static class SalariedEmployee extends Employee {
        private final double yearlySalary;
        SalariedEmployee(String name, double yearlySalary) {
            super(name);
            this.yearlySalary = yearlySalary;
        }
        @Override
        public double monthlyPay() { return yearlySalary / 12; }
    }

    static class HourlyEmployee extends Employee {
        private final double hourlyRate;
        private final int hoursWorked;
        HourlyEmployee(String name, double hourlyRate, int hoursWorked) {
            super(name);
            this.hourlyRate = hourlyRate;
            this.hoursWorked = hoursWorked;
        }
        @Override
        public double monthlyPay() { return hourlyRate * hoursWorked; }
    }

    static double totalPayroll(List<Employee> employees) {
        double total = 0;
        for (Employee e : employees) {
            total += e.monthlyPay();
        }
        return total;
    }

    public static void main(String[] args) {
        List<Employee> staff = List.of(
                new SalariedEmployee("Asha", 60_000),
                new HourlyEmployee("Ravi", 20, 120),
                new SalariedEmployee("Meera", 48_000));
        for (Employee e : staff) {
            System.out.println(e.getName() + ": " + e.monthlyPay());
        }
        System.out.println("Total: " + totalPayroll(staff));
    }
}
```

Output:

```
Asha: 5000.0
Ravi: 2400.0
Meera: 4000.0
Total: 11400.0
```

`totalPayroll` only knows about `Employee`. The call `e.monthlyPay()` runs the salaried formula for salaried employees and the hourly formula for hourly ones: Java picks the method from the object's actual class.

If the company adds contractors next year, you write a `Contractor` class with its own `monthlyPay()`, and `totalPayroll` works with it unchanged.

`Employee` is `abstract` here, because a plain "employee" with no way of being paid makes no sense. If you haven't read [Abstract classes](info:abstract-classes) yet, a normal class whose `monthlyPay()` returns `0` works too.
