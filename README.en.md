# xcap

[日本語](README.md)

A small Windows tool that **saves X (Twitter) posts as images, one post per image, with a single key (F9)**.
Saved images appear in a list right away, so you can check that each capture worked.

- Free. No installation: unzip and run `xcap.exe`.
- Nothing is sent to the internet. Images and settings stay on your PC.

## What it does

| Key | What is saved |
|---|---|
| **F9** on X | The top post on the screen, cropped |
| **Shift+F9** on X | Every post on the screen, one image each |
| F9 on a long post | The visible part first. Scroll and press F9 again to save the rest |
| F9 on another window | The whole window |

- The same post is never saved twice.
- If you copy a post's link before pressing F9, its URL is stored in the image.
- Long posts: if you do not need the rest, scroll to the next post and press F9 twice (the first press shows "Does not join the previous screen", the second saves the next post).
- After saving, the xcap window comes to the front with the saved image selected. Your keys stay with the browser, and the xcap window is not captured. You can turn this off in Settings ("After saving").

## Tested X pages

Home, Bookmarks, a profile's posts, an opened post, and Trends.

## Requirements

- Windows 10 (64-bit). Windows 11 is not tested yet.
- Chrome.
- X in light mode or dark mode. Dark mode has been tested on fewer pages so far.
- Tested with X in Japanese and English (the Trends page in English has not been tested yet).

## Getting started

1. Unzip the folder somewhere you can write to (for example `Documents\xcap`, not `C:\Program Files`).
2. Run `xcap.exe`. If Windows shows "Windows protected your PC", click "More info" and then "Run anyway" (the app is not signed).
3. Open X in your browser, put the post you want at the top of the screen, and press **F9**.

xcap stays in the system tray. Images are saved in the `screenshots` folder next to `xcap.exe` (you can change this in Settings).
The language follows Windows (Japanese or English). You can change it in Settings.

## Problems

Please report problems in [Issues](https://github.com/aries-jp/xcap/issues) (a GitHub account is needed). Issues are public, so check that screenshots do not show anything private.

## License

Free to use. See LICENSE.txt.

Author: aries  
X: https://x.com/aries_jp  
GitHub: https://github.com/aries-jp/xcap
