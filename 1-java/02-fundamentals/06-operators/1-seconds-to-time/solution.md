```java
int totalSeconds = 3725;
int hours = totalSeconds / 3600;
int minutes = (totalSeconds % 3600) / 60;
int seconds = totalSeconds % 60;
System.out.println(hours + "h " + minutes + "m " + seconds + "s");
```
