CC Search Browser Extension does not collect any data.

- It has no home server.
- It doesn't embed any kind of analytic hooks in its code.

The only time CC Search Extension connects to a remote server is when:
- You search for images or when you preview your bookmarks to fetch thumbnails and related metadata.
- The extension updates the Providers Filter list.

CC Search Extension uses [CC Catalog API](https://api.creativecommons.engineering/) for the above-mentioned tasks, which itself is also an Open-Source project of Creative Commons. Check its code [here](https://github.com/creativecommons/cccatalog-api).

The list of CC Catalog API endpoints used in the extension are:
- [/image/search](https://api.creativecommons.engineering/#operation/image_search)
- [/image/{identifier}](https://api.creativecommons.engineering/#operation/image_detail)
- [/statistics/image](https://api.creativecommons.engineering/#operation/image_stats)