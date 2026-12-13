## anarchySF

AnarchySF is an online archive of the intersection between anarchy and science fiction. This archive is an open-source repository of anarchist or anarchy-adjacent science fiction. Featured on the site are books, movies, and other media which are either anarchist in their politics or of interest to anarchists.

This archive was first collected and organized by [Ben Beck](http://benbeck.co.uk), who gathered and maintained it for the better part of four decades (!) As of 2019, it was redesigned and re-built by Eden Kupermintz and Yanai Sened as a collaborative effort.

Built with [the LibDoc template](https://github.com/ita-design-system/eleventy-libdoc) and running on [11ty](https://www.11ty.dev/).

## Contributing

We welcome any and all contributions to the site and especially appreciate fixes to existing entries or additions of new entries.

* For mistakes like typos, dead links, bad images and the such, please **Open an Issue for this repository**.

* For substantial fixes to the content (re-writes, corrections beyond one word, rephrasing), please open a Pull Request directly to main editing the relevant Markdown file. Please leave a summary in the PR of what you changed; we're doing this in our free time and every little bit helps!

* For new additions, please also submit detailed PRs. The archive and tag pages will automatically update once you've added your Markdown file, no additional code is needed. **Note: this will only work properly if your front-matter is correct. See below for specifications**.

## Running the Site Locally

If you want to build a local copy of the site:

1) Clone the repo and install prerequisites with `npm install`.
2) Run `npx @11ty/eleventy --serve`. The site will be available at `http://localhost:8080`, with hot reloading.

## Site Structure

Each entry in the archive is its own Markdown file. Simply navigate to the `pages` folder, find the letter under which the entry would be found (`0` for titles starting with a number) and then search for the file. File names are the entry's folder name with the spaces removed, like `UrsulaK.LeGuin.md` or `TheMatrix.md`.

The rest of the pages on the site (like the about page) are found in the root folder. **At this time, we are not accepting contributions of new pages, only new entries to the archive**.

## Front-matter

The archive and tag pages rely on the accuracy of the front-matter of each file. The parameters and specifications are as follows:

* `tags:` two values. First, the letter under which the entry falls, in capitals (`MISC.` for titles starting with a number). For books, **use the first letter of the author's last name**. For films, TV and games, **use the first letter of the work's name**, ignoring "The", "A" and the such. Second, the format: `book`, `film`, `TV`, `game`, `comic`, `publisher`, `magazine`, `art installation` or `other`.

* `title:` the entry's heading. For books, "Creator - Work". For films, TV and games, "Work - Creator".

* `creator:` the name of the author, director or creator, first name and then last name.

* `work:` the name of the work (or works). Title casing should be used.

* `filedBy:` `creator` for books, `work` for films, TV and games. This is what decides how the entry is listed.

* `sortKey:` the name the entry is filed and sorted under. For books, last name first ("Le Guin, Ursula K."). For films, the work's name with any leading article moved to the end ("Matrix, The"). It must start with the letter in `tags`; the build will warn you if it doesn't.

* `permalink:` the entry's address, lowercase with hyphens. For books, the creator's name, or creator and work if the creator already has an entry. For films, TV and games, the work's name, or work and creator if another work shares the name. Every permalink must be unique or the build will fail.

* `layout:` and `date:` always the same, as in the template below.

A new entry should look like this:

```
---
date: git Last Modified
layout: libdoc_page.liquid
permalink: ursula-k-le-guin-the-dispossessed/index.html
tags:
- L
- book
title: "Ursula K. Le Guin - The Dispossessed (1974)"
creator: "Ursula K. Le Guin"
work: "The Dispossessed (1974)"
filedBy: creator
sortKey: "Le Guin, Ursula K."
---

Your entry goes here.
```

## Code of Conduct

**Please note** that anarchySF operates under the Contributor Covenant Code of Conduct. By participating in this project you agree to abide by its terms. You can find the Code of Conduct <a href="codeofconduct.md">here</a>. All violations should be reported to [Eden Kupermintz](mailto:eden@heavyblogisheavy.com).
