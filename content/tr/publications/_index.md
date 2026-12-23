---
title: "Yayınlar"
type: landing
url: yayinlar/
aliases: ['/yay-nlar/']
# Tek tek yayın sayfası üretilmez; başlıklar doğrudan DOI'ye bağlanır.
cascade:
  - build: {render: never, list: always}
    target: {kind: page}
sections:
  - block: publication-list
    content:
      title: "Yayınlar"
      groups:
        - {title: "SCI-Expanded Kapsamındaki Makaleler", category: sci}
        - {title: "ESCI Kapsamındaki Makaleler", category: esci}
        - {title: "Diğer Akademik Dergilerdeki Makaleler", category: diger-dergi}
        - {title: "Kongre ve Sempozyum Bildirileri", category: bildiri}
        - {title: "Kitap ve Kitap Bölümleri", category: kitap}
---
