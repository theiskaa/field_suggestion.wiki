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

## Implement custom searching
By resolving [#34](https://github.com/theiskaa/field_suggestion/issues/31) we can provide our own searching functionality. <br>
As default, the `FieldSuggestion` widget uses contains searching functionality. So, it just looks if the matcher includes or does not user's input.

We can add our own searching functionality by providing `customSearch` property. 

```dart
FieldSuggestion(
  ...
  customSearch: (_, __) => true; // Means: keep open suggestion box.
)
```
OR (as default)
```dart
FieldSuggestion(
  ...
  customSearch: (item, input) => item.contains(input);
)
```
And etc. <br>
You can develop your searching style and use it instead of the default searching style.

