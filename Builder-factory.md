Builder factory is a game-changer for the `FieldSuggestion` widget. It makes you able to create your own suggestion items, with easy way.

It requires to take `suggestionList`, `textController`, and `itemBuilder`. <br>
I guess you know a little bit about `suggestionList` and `textController` so I won't explain them in this article. But it's ok, you can read about [the basic required parameters](https://github.com/theiskaa/field_suggestion/wiki/Make-ready-your-home-widget-by-creating-required-options-for-FieldSuggestion) for the `FieldSuggestion` widget to get the idea of them. Please read the article about the required parameters and then come back here.

---

<img src="https://raw.githubusercontent.com/theiskaa/field_suggestion/develop/example/assets/builder.gif" align = "right" height = "250px">

```dart
FieldSuggestion.builder(
  fieldDecoration: InputDecoration(
    hintText: 'Email', // optional
    labelText: 'Email' // optional
  ),
  textController: textEditingController,
  suggestionList: suggestionsList,
  itemBuilder: (BuildContext context, int index) {
    return GestureDetector(
      onTap: () => textEditingController.text = suggestionsList[index],
      child: Card(
        child: ListTile(
          title: Text(suggestionsList[index]),
          leading: Container(
            height: 30,
            width: 30,
            decoration: BoxDecoration(
              color: Colors.blueGrey,
              shape: BoxShape.circle,
            ),
            child: Center(
              child: Text(suggestionsList[index][0].toUpperCase()),
            ),
          ),
        ),
      ),
    );
  },
),
```

--- 

### Builder specific required properties:
- `itemBuilder`: Takes a function that has to return a widget. And receives context and item index.


