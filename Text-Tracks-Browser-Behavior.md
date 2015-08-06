Browsers have some interesting behavior around text tracks / captions. This document outlines those differences in behavior.

## Chrome

- [Open Chromium issue](https://code.google.com/p/chromium/issues/detail?can=2&start=0&num=100&q=captions%20showing&colspec=ID%20Pri%20M%20Week%20ReleaseBlock%20Cr%20Status%20Owner%20Summary%20OS%20Modified&groupby=&sort=&id=388588)
- If there is no `<track>` with a `default` attribute, a `<track>` with `srclang` matching the client's locale (i.e. system locale) will be used. For example, if your system language is French, a `<track>` with `srclang="fr"` will be played without your input.

## Firefox

- Firefox will not play any track by default unless it has the `default` attribute.

## Internet Explorer

- IE9, IE10, and IE11 will not play any track by default unless it has the `default` attribute.

## Safari

- On OS X, if there is no `<track>` with a `default` attribute, a `<track>` with `srclang` matching the client's locale (i.e. system locale) will be used. For example, if your system language is French, a `<track>` with `srclang="fr"` will be played without your input.
- On iOS, if there is no `<track>` with a `default` attribute, the first `<track>` will be played.
- On iOS, there is always an "Unknown" track that gets added by some mysterious process.