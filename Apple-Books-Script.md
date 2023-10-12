When copying text from _Books_ on iOS or macOS, metadata is automatically added to the text, e.g.:
```
“To bind this class using Ninject”

Excerpt From: Adam Freeman. “Pro ASP.NET MVC 5.” iBooks. https://itunes.apple.com/WebObjects/MZStore.woa/wa/viewBook?id=4CB3769B56E7D2A905C0332D53D7E31D
```

With this script the metadata is removed and only the selected text is pasted.

```js
// Script to remove the meta information when copying text in Apple Books app.
export function appleBooks(input) {
  // Extract the text before "Excerpt From"
  let match = input.match(/“(.*?)”\n\nExcerpt From/s);
  if (match) {
    return match[1].trim();
  }

  // If there's no "Excerpt From" in the text, return the whole text
  return input.trim();
}
```