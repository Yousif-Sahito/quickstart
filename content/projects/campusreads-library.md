---
title: "CampusReads Library"
description: "A local PHP and MySQL library-management demonstration for a university Web Engineering lab."
summary: "Browse a book catalogue, submit borrowing requests, and manage loans and catalogue records."
ShowBreadCrumbs: true
ShowToc: true
ShowReadingTime: false
sourceUrl: "https://github.com/Yousif-Sahito/Library"
cover:
  image: "/images/projects/campusreads-home.png"
  alt: "CampusReads library home page"
techStack: "PHP · MySQL"
---

## Overview

CampusReads is a local library-management demonstration for a university Web Engineering lab. Students can browse books and request loans; the dashboard supports loan and catalogue management.

![CampusReads home page](/images/projects/campusreads-home.png)

## Main pages

- **Home:** introduces the library and highlights catalogue information.
- **Catalogue:** searches and filters books and shows availability.
- **Borrow form:** collects a borrowing request and selected book.
- **Dashboard:** manages loans and catalogue records.

![CampusReads book catalogue](/images/projects/campusreads-catalogue.png)

![CampusReads borrowing form](/images/projects/campusreads-borrow-form.png)

## Local-demo scope

The README provides setup instructions for XAMPP and MySQL and explicitly says the demo has no login and is intended only for local use with fictional information. Mutations use POST requests and CSRF tokens; borrowing, returns, and quantity changes use transactions and row locks.
