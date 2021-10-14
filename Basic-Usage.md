That's the first style of using the `FieldSuggestion` widget. It's too easy to create, let's see: <br>

We need to create the `textEditingController` and `suggestionList` <br>
And before starting, I've to mention you should first look at [Make ready your home widget by creating required options for FieldSuggestion](https://github.com/theiskaa/field_suggestion/wiki/Make-ready-your-home-widget-by-creating-required-options-for-FieldSuggestion) to understands the first steps of the `FieldSuggestion` widget.

<img src="https://raw.githubusercontent.com/theiskaa/field_suggestion/develop/example/assets/default.gif" align = "right" height = "200px">

```dart
FieldSuggestion(
  textController: textEditingController,
  suggestionList: suggestionList,
  fieldDecoration: InputDecoration(
    hintText: 'Email', // optional
    labelText: 'Email' // optional
  ),
),
```



**Let's explain what means each property that we pass to the `FieldSuggestion` widget:**
- `textController`: Takes the `TextEditingController` class to make it able to manipulate the field placed on the background.
- `suggestionList`: Takes `List<dynamic>` suggestions to generate matches appropriate to the user's input
- `fieldDecoration`: Takes `InputDecoration` and puts it to field's decoration.