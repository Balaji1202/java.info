At **point 1**, only Ravi's account can be collected.

- Asha's account: `a` no longer points to it, but `c` still does, so it's reachable.
- Ravi's account: `b` was its only reference, and `b` is now `null`.
- Meera's account: `a` points to it.

At **point 2**, Asha's account can be collected too. `c = a` moved `c` to Meera's account, so nothing refers to Asha's anymore. Meera's account is still reachable through both `a` and `c`.

"Can be collected" doesn't mean "is collected right away". The garbage collector frees the memory whenever it decides to run.
