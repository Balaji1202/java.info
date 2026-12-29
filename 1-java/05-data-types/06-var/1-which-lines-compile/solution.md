Lines 1, 2, 6 and 7 compile. Lines 3, 4 and 5 don't.

- **1**: `total` is an `int`.
- **2**: `names` is an `ArrayList<String>`.
- **3**: error. There's no value to infer the type from: `cannot infer type for local variable price`.
- **4**: error. `null` doesn't say which type it should be: `cannot infer type for local variable nothing`.
- **5**: error. `total` was inferred as `int` on line 1, and its type never changes. A `double` doesn't fit into an `int`: `incompatible types: possible lossy conversion from double to int`.
- **6**: `scores` is a `List<Integer>`.
- **7**: fine, `names` is a list of strings.

Line 5 is the important one: `var` doesn't make a variable "any type". It picks one type, once, from the initial value.
