---
title: "Publications"
type: landing
url: publications/
# Tek tek yayın sayfası üretilmez; başlıklar doğrudan DOI'ye bağlanır.
cascade:
  - build: {render: never, list: always}
    target: {kind: page}
sections:
  - block: publication-list
    content:
      title: "Publications"
      groups:
        - {title: "Articles Indexed in SCI-Expanded", category: sci}
        - {title: "Articles Indexed in ESCI", category: esci}
        - {title: "Articles in Other Academic Journals", category: diger-dergi}
        - {title: "Conference and Symposium Papers", category: bildiri}
        - {title: "Books and Book Chapters", category: kitap}
---
