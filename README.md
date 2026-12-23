# Starlight Booth

[Open the photo booth](https://starlight-booth.vercel.app/)

Starlight Booth turns camera shots or uploaded photos into a downloadable collage. The editor lets you change a single photo while keeping the rest of the layout.

## Make a collage

1. Choose **Start camera** and allow camera access, or choose **Upload photos** to use existing pictures.
2. Choose a collage layout. Select a photo to replace it, retake it or remove it.
3. Preview the result and choose **Save collage**. Use **Download PNG** to save a copy. Sharing and clipboard options depend on browser support.

## Run locally

The interface, styles and browser logic are in [index.html](index.html). From the repository folder, run `python3 -m http.server 8000 --bind 127.0.0.1` and open [localhost](http://127.0.0.1:8000/).

To check the editor without a camera, upload two images, replace one, then download the PNG and compare it with the preview.
