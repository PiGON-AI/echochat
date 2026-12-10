# Third-Party Notices

EchoChat bundles the following third-party software and data. License texts
are reproduced here or shipped beside the files, as their licenses require.

## emoji-picker-element (the emoji palette)

The emoji palette behind **+** is
[emoji-picker-element](https://github.com/nolanlawson/emoji-picker-element)
(© Nolan Lawson), npm package `emoji-picker-element` version **1.30.0**,
under the **Apache License 2.0**. It ships as `echochat/emoji/picker.js`.

**Modified** by EchoChat, as the Apache License asks us to state: its two
scripts (`database.js` and `picker.js`) are joined into one; their module
lines are removed; the address it would load its emoji list from is replaced
by a name answered from the bundled list, so nothing is ever requested; its
inline stylesheet and style attributes go through the page's style object
instead, which the drawer's security policy allows; and web addresses in its
comments are removed. The file's header names these changes and the SHA-256
of the original files.

License text: `echochat/emoji/LICENSE.txt`.

## emoji-picker-element-data (the emoji list)

The list of emoji with their names and search words is
[emoji-picker-element-data](https://github.com/nolanlawson/emoji-picker-element-data)
(© Nolan Lawson), npm package `emoji-picker-element-data` version **1.9.0**,
file `en/emojibase/data.json`, under the **Apache License 2.0** (the same
license text as above). It ships as `echochat/emoji/data.js`, the same data
written as a script so the drawer never has to fetch it.

## Emojibase (where the emoji list comes from)

emoji-picker-element-data is built from
[Emojibase](https://github.com/milesj/emojibase)'s data, npm package
`emojibase-data` version **18.0.0**, under the **MIT License**:

```
MIT License

Copyright (c) 2017-2019 Miles Johnson

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## The emoji themselves

The emoji pictures are not bundled: the palette shows them in your own
system's emoji font.

## Everything else

EchoChat's code and art are its own; its sounds and who made them are
listed in [CREDITS.md](CREDITS.md). See also [LICENSE](LICENSE).
