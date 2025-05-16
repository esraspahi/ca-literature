---
title: CA Literature
---
# Conversation Analysis Literature Index

## Books
```dataview
TABLE authors, year, publisher
FROM "content/CA Literature/Books"
SORT year DESC
```





## Articles

### Theoretical Articles

```dataview
TABLE authors, book, pages
FROM "content/CA Literature/Articles"
WHERE contains(type, "theoretical")
SORT authors
```


### Research Articles

```dataview
TABLE authors, year, journal
FROM "content/CA Literature/Articles"
WHERE contains(type, "research")
SORT year DESC
```
