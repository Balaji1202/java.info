importance: 4

---

# At most three calls at a time

A partner's reporting service breaks if it gets more than three requests at the same time. Your program runs 20 tasks, each on its own virtual thread, and each task calls the service:

```java
static void callReportService() throws InterruptedException {
    Thread.sleep(100);   // pretend to wait for the slow service
}
```

Make sure no more than three calls are in progress at any moment. To check, count how many tasks are inside the call at the same time, and print the highest number you saw. It should be 3.
