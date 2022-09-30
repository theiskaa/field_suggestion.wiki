## Highlighting Matchers
By resolving [#31](https://github.com/theiskaa/field_suggestion/issues/31) we can highlight matches (suggestions). <br>
So, to do that, field suggestion includes special made package [highlightable](https://pub.dev/packages/highlightable). <br>
> However, you can use it without field suggestions. So it's independent from FieldSuggestion.


We just have to use `HighlightText` instead of normal `Text` widget in our tile's title.
So, it basically takes actual text (to highlight) and highlightable word (to provide highlightable letters/words) 
```dart
FieldSuggestion(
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

## Excellent Searching
As you know, the `search` option is required for FieldSuggestion. It gives developers accessibility to use their designing skills.
As explained in [How It Works](https://github.com/theiskaa/field_suggestion/wiki/How-It-Works) article field suggestion uses search algorithm that
you defined before to generate matchers from input and suggestions.

1. **Ignore case sensitiveness** <br/>
_To ignore case sensitiveness, you could make two fields upper-case or lower-case._
```dart
FieldSuggestion(
  search: (item, input) {
      return item.toString().toLowerCase().contains(input.toLowerCase());
      
      ... or ...

      return item.toString().toUpperCase().contains(input.toUpperCase());
  }
  ...
)
```

2. **Make able to auto close suggestion box when, input is empty or selected.** <br/>
_Note: yes, you can do that without using box controller, which represents the power of providing search algorithm manually._
```dart
FieldSuggestion(
  search: (item, input) {
      if(input.isEmpty || item == input) retrun false
      ...
  }
  ...
)
```

