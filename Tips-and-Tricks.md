## Highlighting Matchers
By resolving [#31](https://github.com/theiskaa/field_suggestion/issues/31) we can highlight matches (suggestions). <br>
So, to do that, field suggestion includes special made package [highlightable](https://pub.dev/packages/highlightable). <br>
However, you can use it without field suggestions. So it's independent of FieldSuggestion.

**Use builder factory of FieldSuggestion to make able using `HighlightableText`** <br>
And now we can use `HighlightText ` instead of normal `Text` widget in our tile's title.
So, it basically takes actual text (to highlight) and highlightable word (to provide highlightable letters/words) 
```dart
FieldSuggestion.builder(
  ...
  itemBuilder: (context, index) {
    return ListTile(
      title: HighlightText(
        suggestionList[index], 
        highlightableWord: textEditingController.text,
        detectWords: true,
      )
    );
  },
)
```