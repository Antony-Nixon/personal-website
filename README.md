# Personal Website

A framework-free static portfolio site with an editorial dark-plum and copper visual system.

## Public release status

This repository currently contains documentation only. The deployable website build is staged locally while its public content is reviewed for privacy and intentional disclosure.

The eventual public package will include only:

- sanitized portfolio copy
- public project descriptions
- visual assets cleared for publication
- static HTML, CSS, and JavaScript required to run the site

It will not include private contact details, personal addresses, compensation information, resumes, credentials, unpublished client material, or local handoff archives.

## Intended structure

```text
dist/
  index.html
  *.css
  *.js
  assets/
  robots.txt
  sitemap.xml
```

## Local preview

When the reviewed `dist/` package is released:

```bash
python -m http.server 8000 --directory dist
```

## Status

Public-release staging in progress.
