# Editing Guide

Content lives as Markdown files in the `docs/` folder of the repository. The menu is defined in `mkdocs.yml`.

## Add or edit a page

1. Create or edit a `.md` file inside `docs/` (each song has its own page in `docs/songs/<letter>/`).
2. If it is a new page, add it to the `nav:` section of `mkdocs.yml`.
3. Commit and push to `main`. The site republishes automatically in a couple of minutes.

## Song entry format

Each song lists artist, writers, first release, a reference link, and a table of official versions: version name, type (studio / remix / promotional mix), remixer, release, year, length and notes. The remixer column feeds a future remixer index with participation counts.

Live versions are out of scope. Where a remix or edit carries no remix credit, it is credited to the original mixer or producer.

Each remixer has their own page; joint credits link to each person separately.

Remixer pages include links to Discogs and official social profiles where they exist.

External links open in a new tab. Only direct artist profiles are linked, not representatives or agencies.

Aliases get their own page, cross-linked with the main name, with the same participations. Each remixer page starts with a short biography naming their main collaborations.
