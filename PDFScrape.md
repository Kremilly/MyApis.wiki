List all PDF files found at a given URL

## Example of request

```shell
https://api.kremilly.com/pdfscrape?pdf=YOUR_URL
```

### Queries Parameters

* `pdf`: Set the PDF file URL
* `width`: Set the with of thumbnail
* `height`: Set the height of thumbnail
* `page`: Set the page number of file for generate thumbnail
* `url`: Set the URL for make scrape

### Data returned by the API

* `url` PDF file url
* `name` Name of pdf file
* `pages` Pages total of document
* `size` Size (in bytes) of document
* `encrypted` Document password status
* `status_code` HTTP status code of document