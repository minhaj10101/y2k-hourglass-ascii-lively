# Y2K Hourglass ASCII

An interactive 3D ASCII hourglass for Lively Wallpaper. Amber grains trickle through the glass against a drifting field of punctuation stars. Grab the glass and shake it to send the sand tumbling.

![Amber ASCII hourglass against a dark starfield](preview.png)

**[Download the Lively Wallpaper ZIP](https://github.com/minhaj10101/y2k-hourglass-ascii-lively/raw/refs/heads/main/y2k-hourglass-ascii-lively.zip)**

## Install

1. Download the ZIP above and leave it zipped.
2. Open Lively Wallpaper and drag the ZIP into its main window to import it.
3. Select **Y2K Hourglass ASCII** in your wallpaper library.

## Play with the sand

| Action | Effect |
| --- | --- |
| Drag the glass | Move it around and shake the grains loose |
| Drag a top or bottom cap | Tilt the glass and change how the sand falls |
| Drag the background | Rotate the view |
| Double-click, press **Space**, or choose **FLIP** | Turn the hourglass over |
| Toggle **AUTO** | Flip automatically when the upper chamber is nearly empty |
| Press **R** or choose **RESET** | Return the hourglass to its starting state |

Keyboard shortcuts work when the wallpaper has keyboard focus.

## How it works

The wallpaper uses HTML Canvas to draw a 3D scene one monospace character at a time. A depth buffer determines which characters are visible, and the sand simulation responds to gravity, tilt, and the acceleration of the glass as you drag it.

The ZIP contains the standalone HTML, the preview image, and Lively's metadata file. To try it in a browser, extract the ZIP and open the HTML file.

Wallpaper by **MMA**, as credited in the package metadata.
