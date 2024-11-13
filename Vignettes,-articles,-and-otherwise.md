This document is to specify how we are storing various documents. They can fall into one of three categories:

| Type                   | Appears on CRAN | Appears on Website | Folder               | Additional Steps                                                                                   |
|------------------------|-----------------|--------------------|----------------------|-----------------------------------------------------------------------------------------------------|
| **Vignettes**          | Yes             | Yes               | vignettes           | Add an entry to [_pkgdown.yml](https://github.com/benbhansen-stats/propertee/blob/main/_pkgdown.yml).                                                                            |
| **Articles**           | No              | Yes               | vignettes           | Add an entry to [_pkgdown.yml](https://github.com/benbhansen-stats/propertee/blob/main/_pkgdown.yml). Add entries to [.Rbuildignore](https://github.com/benbhansen-stats/propertee/blob/main/.Rbuildignore) to exclude relevant files from CRAN.<sup>1</sup>                                    |
| **Developer Documents**| No              | No                | developer_docs|    |



Building the package will by default include any document it can build inside the /vignettes folder, as long as it isn't on .Rbuildignore.

Building the website also includes every document inside /vignettes, ignoring .Rbuildignore. If an article does not appear in the Menu, it is still accessible, there just is no link. (We could potentially use this if we wanted deverloper accessible from the open web but to require a direct link from us; but there's always the potential for robots to crawl them and end up in a search index.)

Files in /developer_docs are never automatically build; but feel free to add a Makefile to it.

1. Originally, we stuck all articles in the /vignettes/not-for-cran folder. However, a) this makes URLs ugly, and b) we used this folder for both Articles and Developer Documents, so this was clumsy. Instead, we'll add a manual exclusion for each document.