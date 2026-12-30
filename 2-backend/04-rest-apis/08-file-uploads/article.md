deep: true

---

# File uploads and downloads

This is a deep dive: it builds on [Controllers and routing](info:controllers) and [Reading and writing files](info:read-write-files). You can skip it and continue with [The life of a request](info:request-lifecycle).

Profile pictures, CSV imports, invoices as PDFs: many APIs move files. This article covers receiving uploads, sending downloads, and where to store the files.

## Receiving an upload

Browsers and HTTP clients upload files as `multipart/form-data`. In Spring MVC, a file part arrives as a `MultipartFile`:

```java
@PostMapping(path = "/api/imports", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
@ResponseStatus(HttpStatus.ACCEPTED)
public ImportResponse importBookmarks(@RequestParam("file") MultipartFile file) throws IOException {
    if (file.isEmpty()) {
        throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "File is empty");
    }
    if (!"text/csv".equals(file.getContentType())) {
        throw new ResponseStatusException(HttpStatus.UNSUPPORTED_MEDIA_TYPE, "Only CSV files are accepted");
    }
    try (InputStream in = file.getInputStream()) {
        return importService.importCsv(in);
    }
}
```

Try it with curl:

```bash
curl -F "file=@bookmarks.csv;type=text/csv" http://localhost:8080/api/imports
```

Useful `MultipartFile` methods: `getOriginalFilename()`, `getContentType()`, `getSize()`, `getInputStream()`, `getBytes()`, and `transferTo(Path)`.

### Size limits

Spring Boot limits uploads to 1 MB per file and 10 MB per request by default. Change them deliberately:

```properties
spring.servlet.multipart.max-file-size=5MB
spring.servlet.multipart.max-request-size=6MB
```

Larger uploads are rejected before your code runs, with a `MaxUploadSizeExceededException`, which you can map to 413 Content Too Large in your [exception handler](info:error-handling-api).

## Treat uploads as untrusted

Uploaded files are a classic attack route:

- **Never use the original file name as a path.** A name like `../../etc/passwd` could escape your folder. Generate your own name, such as a UUID, and keep the original only as metadata.
- **Don't trust the content type** the client sends. If it matters, check the file's actual content (for images, try decoding it; libraries like Apache Tika detect types).
- **Limit size and count**, as above.
- **Never serve uploaded files from your own domain as HTML** without care; a malicious HTML or SVG file can run scripts. Serve them with `Content-Disposition: attachment` or from a separate domain.

## Sending a download

Return the bytes with the right headers:

```java
@GetMapping("/api/exports/bookmarks.csv")
public ResponseEntity<byte[]> export() {
    byte[] csv = exportService.toCsv();
    return ResponseEntity.ok()
            .contentType(MediaType.parseMediaType("text/csv"))
            .header(HttpHeaders.CONTENT_DISPOSITION,
                    ContentDisposition.attachment().filename("bookmarks.csv").build().toString())
            .body(csv);
}
```

`Content-Disposition: attachment` makes browsers save the file instead of displaying it.

For large files, don't load everything into memory. Stream it:

```java
@GetMapping("/api/files/{id}")
public ResponseEntity<Resource> download(@PathVariable UUID id) {
    StoredFile f = storage.find(id);
    return ResponseEntity.ok()
            .contentType(MediaType.parseMediaType(f.contentType()))
            .contentLength(f.size())
            .body(new FileSystemResource(f.path()));   // streamed from disk
}
```

## Where to store files

- **Not in the database**, usually. Large binary columns bloat backups and slow queries. Store metadata (owner, original name, size, type, storage key) in a table, and the bytes elsewhere.
- **Not on the server's local disk**, in most deployments. Containers are replaced on each deploy, and with several instances, a file saved on one isn't visible on the others.
- **Object storage** such as Amazon S3, Google Cloud Storage, Azure Blob Storage or a self-hosted S3-compatible store (MinIO). It's cheap, durable and shared by all instances.

With object storage, a common pattern avoids passing big files through your app at all: your API returns a **pre-signed URL**, a temporary link that lets the client upload or download directly to or from the storage service.

## Summary

- Receive uploads as `MultipartFile`; set `spring.servlet.multipart.*` limits.
- Treat uploads as untrusted: generate file names, verify content, limit size.
- Send downloads with `Content-Disposition: attachment`; stream large files with a `Resource`.
- Store bytes in object storage and metadata in the database; consider pre-signed URLs for large files.
