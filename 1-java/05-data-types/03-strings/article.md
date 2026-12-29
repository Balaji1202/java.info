# Strings

Text is everywhere in programs: names, messages, file contents, JSON. Java represents text with the `String` class.

## Creating strings

```java
String name = "Asha";
String empty = "";
String quote = "She said \"hi\"";     // \" puts a quote inside
String path = "C:\\Users\\asha";      // \\ is one backslash
String twoLines = "line one\nline two"; // \n is a line break
```

Common escape sequences: `\n` (new line), `\t` (tab), `\"` (quote), `\\` (backslash).

For multi-line text, see text blocks in the [next article](info:string-builder).

## Strings are immutable

A `String` can never be changed. Methods that seem to modify a string actually return a **new** one:

```java
String s = "hello";
s.toUpperCase();          // returns "HELLO", but s is unchanged
System.out.println(s);    // hello

s = s.toUpperCase();      // store the new string
System.out.println(s);    // HELLO
```

Forgetting to use the return value is a common beginner bug.

## Length and characters

```java
String word = "Java";
word.length()       // 4
word.charAt(0)      // 'J'  (positions start at 0)
word.charAt(3)      // 'a'
word.charAt(4)      // StringIndexOutOfBoundsException
word.isEmpty()      // false
"   ".isBlank()     // true: empty or only whitespace
```

Looping over the characters:

```java
for (int i = 0; i < word.length(); i++) {
    System.out.println(word.charAt(i));
}

for (char c : word.toCharArray()) {
    System.out.println(c);
}
```

## Searching

```java
String text = "The quick brown fox";

text.contains("quick")       // true
text.startsWith("The")       // true
text.endsWith("fox")         // true
text.indexOf("o")            // 12: first position of "o"
text.lastIndexOf("o")        // 17
text.indexOf("cat")          // -1: not found
```

## Extracting parts

```java
String text = "Hello, world";

text.substring(7)        // "world": from position 7 to the end
text.substring(0, 5)     // "Hello": from 0 up to (not including) 5
```

The end position is **exclusive**, a convention you'll see all over Java.

## Changing case, trimming, replacing

```java
"Hello".toUpperCase()              // "HELLO"
"Hello".toLowerCase()              // "hello"
"  padded  ".strip()               // "padded": removes surrounding whitespace
"a-b-c".replace("-", "+")          // "a+b+c"
"ha".repeat(3)                     // "hahaha"
```

`strip()` is the modern version of `trim()`; it understands all Unicode whitespace.

## Splitting and joining

```java
String csv = "apple,banana,cherry";
String[] fruits = csv.split(",");       // ["apple", "banana", "cherry"]

String joined = String.join(" | ", fruits);   // "apple | banana | cherry"
```

`split` takes a **regular expression**, so characters like `.` and `|` have special meanings. To split on a dot, write `split("\\.")`. See [Regular expressions](info:regex).

## Comparing

As covered in [Comparisons](info:comparison): use `equals`, never `==`.

```java
"java".equals("Java")              // false
"java".equalsIgnoreCase("Java")    // true
"apple".compareTo("banana")        // negative: "apple" sorts first
```

## Joining strings with +

```java
String full = firstName + " " + lastName;
String msg = "You have " + count + " new messages";
```

This is fine for a few pieces. In a loop that builds a long string, use `StringBuilder` instead (see the [next article](info:string-builder)).

## Formatting

```java
String msg = String.format("%s is %d years old", name, age);
String msg2 = "%s is %d years old".formatted(name, age);
```

## Characters and Unicode

Java strings are Unicode, so any language works:

```java
String hindi = "नमस्ते";
String emoji = "👋";
System.out.println(emoji.length());   // 2!
```

Why 2? Internally, a `String` is a sequence of 16-bit `char` values. Most characters fit in one, but some (including many emoji) need two. For everyday text in most languages this doesn't matter. `text.codePoints().count()` counts whole Unicode characters (code points) instead, so it gives 1 for `"👋"`. Even that isn't always what a person sees: `"नमस्ते"` is 6 code points but looks like 3 letters. Counting what users see precisely needs `java.text.BreakIterator`.

## Summary

- Strings are immutable: methods return new strings, so store the result.
- `length()`, `charAt()`, `substring()`, `indexOf()`, `contains()` cover most needs.
- `split` turns text into an array; `String.join` does the reverse.
- Compare with `equals`. Use `isBlank()` to check for empty or whitespace-only text.
