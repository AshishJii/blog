---
title: "Fixing the College ERP"
date: 2025-12-30
cover:
  image: "/blog/posts/ErpSense_thumbnail.webp"
  alt: "Erpsense Cover Image"
  caption: ""
---

ErpSense crossed 300 downloads recently. Yo.

Funny to look back at how it started. It began as a small browser script I built for myself because I was getting increasingly frustrated with our college ERP.

It started with the CR Wall. I had to search for my name in a huge page containing over a hundred tables. The browser's built-in search wasn't much help since it searched the entire page. Finding my name meant going through a lot of irrelevant matches before reaching the right table.

So, I skimmed through a *how to build extensions 101* guide and coded a small extension that added a search bar above each table. While I was at it, I added expand and collapse buttons too. Some of those tables were ridiculously long, and scrolling through them was another annoyance.

I shared it in our class group, and a few people asked me to share it with them. I had no idea how to explain manual installation from a ZIP file to everyone, so I created a Firefox Add-ons account, gave the extension an icon, uploaded it, and shared the link. Much easier.

As more people started using it, I got feedback and began noticing other things that could be improved. The dashboard was cluttered, some common tasks involved too many steps, and the attendance request workflow was particularly annoying. I had to navigate to a different section to upload media, return to the request page, and then select the uploaded file while filling out the request.

There were also repetitive tasks that could be automated. Gradually, I started adding features to address these problems and eventually published a Chrome version too. One thing I was careful about was making sure that an ERP website update wouldn't break the experience for users. I avoided extensive changes to the original interface for this reason. I also added a small tweak button that lets users disable the UI modifications on a page whenever they need to. Privacy was another thing I kept in mind while developing the extension. Some features could have been easier to implement through a central server, but I chose local processing wherever possible. I'd rather take an extra second than introduce unnecessary data collection.

Eventually, I started sharing the extension beyond my class. I still don't know much about marketing a product, so most of it has been word of mouth and sharing the link wherever I could.

And now, it has crossed 300 downloads.

It's not a huge number, but it's nice to know that something I built to solve my own annoyance has been useful to other people too. Even if it saves someone a few minutes or makes using the ERP a little less frustrating, that's good enough for me.

Let's see where it goes.

**Links**

- [Chrome Web Store](https://chromewebstore.google.com/detail/erpsense-psit/cemfoagomhonpemjnjehciigjieojfao)
- [GitHub Repository](https://github.com/AshishJii/ErpSense)