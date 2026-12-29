importance: 4

---

# The largest files

Write `static List<Path> largestFiles(Path folder, int n)` that returns the `n` largest regular files in `folder` and all its subfolders, biggest first. Folders themselves don't count.

For example, `largestFiles(Path.of("Downloads"), 3)` might return `[Downloads/movie.mp4, Downloads/photos/trip.zip, Downloads/report.pdf]`.
