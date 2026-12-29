importance: 3

---

# Automatic titles

Make `title` optional when creating a bookmark. If it's missing, fetch the page and use its HTML `<title>`. If the page can't be fetched within two seconds, fall back to the URL itself. Saving a bookmark must never fail because the other website is slow or down.
