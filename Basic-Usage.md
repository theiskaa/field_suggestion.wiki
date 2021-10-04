That's the first style of using the `FieldSuggestion` widget. It's too easy to create, let's see: <br>

We need to create the `textEditingController` and `suggestionList` <br>
And before starting, I've to mention you should first look at [Make ready your home widget by creating required options for FieldSuggestion](https://github.com/theiskaa/field_suggestion/wiki/Make-ready-your-home-widget-by-creating-required-options-for-FieldSuggestion) to understands the first steps of the `FieldSuggestion` widget.

<img src="https://raw.githubusercontent.com/theiskaa/field_suggestion/develop/example/assets/default.gif" align = "right" height = "200px">

```dart
FieldSuggestion(
  textController: textEditingController,
  suggestionList: suggestionList,
  hint: 'Email',
),
```



**Let's explain what means each property that we pass to the `FieldSuggestion` widget:**
- `textController`: Takes the `TextEditingController` class to make able manipulating the field which placed on the background.
- `suggestionList`: Takes `List<dynamic>` suggestions to generate matchers appropriate to the user's input
- `hint`: Takes `String` We can imagine it like, hint for `TextField` but it will be placed as `hintText` and also as `labelText`.
So the code on background would be something like that:
```dart
InputDecoration(hintText: 'Email', labelText: 'Email'),
```