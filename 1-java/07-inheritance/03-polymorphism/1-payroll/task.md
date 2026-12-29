importance: 5

---

# Payroll

A company has two kinds of employees:

- **Salaried** employees have a yearly salary. Their monthly pay is the salary divided by 12.
- **Hourly** employees have an hourly rate and the number of hours they worked this month. Their monthly pay is rate × hours.

Create a base class `Employee` with a name and a method `monthlyPay()`, and two subclasses, `SalariedEmployee` and `HourlyEmployee`, that override it.

Then write `static double totalPayroll(List<Employee> employees)` that adds up everyone's monthly pay. It must not check which kind of employee it's looking at.

Test it with Asha (salaried, 60,000 a year), Ravi (hourly, 20 per hour, 120 hours) and Meera (salaried, 48,000 a year). The total should be `11400.0`.
