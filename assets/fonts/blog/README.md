# Blog web fonts

- Liberation Serif: unmodified OFL-licensed files from `indico-fonts` 1.2
  (https://pypi.org/project/indico-fonts/). Its license is in
  `LICENSE-Liberation.txt`.
- Blog Han Serif: subsets of the installed Source Han Serif SC Light and
  Medium fonts, renamed after modification. See `OFL.txt` for the copyright
  notices and the SIL Open Font License.

The generated `_sass/_blog-fonts.scss` maps a small common subset to
characters in the current posts, tabs, data and configuration, and maps
remaining characters to range-based fallback subsets. New characters work
without rebuilding, but may require additional downloads.

To refresh the common subset after the blog has grown, install `fonttools`
and `brotli`, then run `python tools/build-blog-fonts.py --optimize-existing`.
This requires Source Han Serif SC Light and Medium installed under
`C:/Windows/Fonts`. Run the script without arguments to rebuild all subsets;
the four OFL-licensed Liberation Serif TTF files must already be present here.
