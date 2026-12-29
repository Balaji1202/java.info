```java
import java.util.Comparator;
import java.util.List;

public class Main {
    record Employee(String name, String dept, double salary, List<String> skills) { }

    public static void main(String[] args) {
        List<Employee> staff = List.of(
                new Employee("Asha", "Engineering", 120_000, List.of("java", "sql")),
                new Employee("Ravi", "Engineering", 95_000, List.of("java", "docker")),
                new Employee("Meera", "Sales", 70_000, List.of("negotiation")),
                new Employee("Kiran", "Sales", 82_000, List.of("crm", "sql")));

        // 1. Names of everyone earning over 80,000, highest paid first
        List<String> wellPaid = staff.stream()
                .filter(e -> e.salary() > 80_000)
                .sorted(Comparator.comparingDouble(Employee::salary).reversed())
                .map(Employee::name)
                .toList();
        System.out.println(wellPaid);

        // 2. Every skill in the company, once each, alphabetically
        List<String> skills = staff.stream()
                .flatMap(e -> e.skills().stream())
                .distinct()
                .sorted()
                .toList();
        System.out.println(skills);

        // 3. Total salary of the Sales department
        double salesTotal = staff.stream()
                .filter(e -> e.dept().equals("Sales"))
                .mapToDouble(Employee::salary)
                .sum();
        System.out.println(salesTotal);

        // 4. Does anyone know Kubernetes?
        boolean anyK8s = staff.stream().anyMatch(e -> e.skills().contains("kubernetes"));
        System.out.println(anyK8s);
    }
}
```

Output:

```
[Asha, Ravi, Kiran]
[crm, docker, java, negotiation, sql]
152000.0
false
```

1. `sorted` must come before `map`: once the stream has been mapped to names, the salaries are gone.
2. `flatMap` turns each employee's list of skills into one stream of skills; `distinct` removes repeats.
3. `mapToDouble` gives a `DoubleStream`, which has `sum()`.
4. `anyMatch` stops as soon as it finds a match, and returns `false` when nothing matches.
