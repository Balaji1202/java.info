```
open database
open file
working
close file
close database
caught: disk full
finally
```

- Resources are opened in the order they're declared: `database`, then `file`.
- When the body throws, the resources are closed **right away**, in reverse order: `file`, then `database`.
- Only then does the `catch` block run. By the time you handle the exception, the resources are already closed.
- `finally` runs last, as always.
