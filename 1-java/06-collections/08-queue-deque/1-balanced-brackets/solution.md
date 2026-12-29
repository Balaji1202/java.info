```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Main {
    static boolean isBalanced(String text) {
        Deque<Character> stack = new ArrayDeque<>();
        for (char c : text.toCharArray()) {
            if (c == '(' || c == '[' || c == '{') {
                stack.push(c);
            } else if (c == ')' || c == ']' || c == '}') {
                if (stack.isEmpty()) {
                    return false;            // a closer with no opener
                }
                char open = stack.pop();
                if ((c == ')' && open != '(')
                        || (c == ']' && open != '[')
                        || (c == '}' && open != '{')) {
                    return false;            // wrong kind of closer
                }
            }
        }
        return stack.isEmpty();              // every opener was closed
    }

    public static void main(String[] args) {
        System.out.println(isBalanced("list.get(scores[i])"));   // true
        System.out.println(isBalanced("{ [ ( ) ] }"));           // true
        System.out.println(isBalanced("(]"));                    // false
        System.out.println(isBalanced("(()"));                   // false
        System.out.println(isBalanced("())("));                  // false
    }
}
```

Every opening bracket is pushed onto the stack. A closing bracket must match the most recent unclosed opener, which is exactly what `pop` returns.

There are three ways to fail:

- a closing bracket arrives when the stack is empty (`"())("`),
- it's the wrong kind (`"(]"`),
- openers are still left on the stack at the end (`"(()"`).
