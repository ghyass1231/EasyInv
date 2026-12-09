# EasyInv

A browser-based inventory tool for counting stock with a barcode scanner. Scan items by location, see quantities update, then export the count to CSV. The interface is in French.

## Try it locally

From the repository root, with Python 3 installed:

```sh
python3 -m http.server 8000
```

Open [localhost:8000](http://localhost:8000/). Keep API sync off for a local walkthrough. Enter a location, then type a sample barcode and press Enter (or use a scanner that acts as a keyboard). Enter the same barcode twice to see the quantity increase. Save the location and select **Export CSV**.

## How it works

- **Location-based counts:** Organize stock by site, floor, room and shelf. Enable only the fields you need.
- **Export:** Download your current session as a CSV. Export before refreshing if you want to keep the count.
- **Optional API sync:** Send records to the companion [EasyInv API server](https://github.com/ghyass1231/easyinv-api-server) when configured.

The interface and inventory logic are in [index.html](index.html). A [web app manifest](manifest.json) and [service worker](service-worker.js) are also included. The local walkthrough does not depend on installation or offline caching.
