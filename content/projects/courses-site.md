---
title: "Courses Site"
description: "A course and lecture-materials platform with public browsing and staff course management."
summary: "Browse published courses, preview and download materials, and manage content through an admin workflow."
ShowBreadCrumbs: true
ShowToc: true
ShowReadingTime: false
sourceUrl: "https://github.com/Yousif-Sahito/Courses-Site"
techStack: "React · Vite · Tailwind CSS · Node.js · Express · MySQL"
---

## Overview

Courses Site is a university course-resource platform. Public visitors can browse published courses, preview materials, and download files; staff can manage courses, departments, and lecture materials.

## Main capabilities

- Search courses and filter by department or category.
- View course details and download attached files.
- Add and edit courses, departments, and lecture-wise materials through the admin workflow.
- Attach common document, presentation, image, and archive formats.

## Architecture

The frontend uses React, Vite, and Tailwind CSS. A Node.js and Express API uses MySQL for course and file metadata, with local disk storage for development uploads.

The README documents public course, category, detail, and download routes, plus authenticated admin operations. It recommends a strong JWT secret, a changed admin password, HTTPS, and moving uploads to object storage when needed.

## Local setup

The repository README describes a local MySQL setup, then separate development servers for the backend and frontend. It also includes a Docker Compose option for MySQL.
