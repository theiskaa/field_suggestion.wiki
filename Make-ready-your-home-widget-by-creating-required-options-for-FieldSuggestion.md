First thing first, we need a text editing controller for our field to actively pass the changes into `FieldSuggestion` widget.
In background, FieldSuggesiton listens to text editing controller and generates suggestions appropriate to your input. 
```dart
final textEditingController = TextEditingController();
```

The second required parameter is a suggestion list. Which can be: `List<String>`, `List<num>` and `List<Object>`.
We need it because the widget has to know where to choose suggestions. So, for instance, you type something into the field (that's your input) and you want to see suggestions appropriate to your input, right? So, then the widget has to know where to generate suggestions by listening to your input.

The `suggestionList` can be `List<String>`.
```dart
List<String> suggestionList = [
 'test@gmail.com',
 'test1@gmail.com',
 'test2@gmail.com',
];
```

The `suggestionList` can be `List<num>`.
```dart
List<int> suggestionList = [1001, 1002, 1003];

// OR

List<double> suggestionList = [10.1, 10.2, 10.3];
```

And also the `suggestionList` can be `List<Object>`. 
Object means classes here. So, you can pass your models/classes as your suggestions.
If you use it, it'd need some changes on your `FieldSuggestion` widget. So please look at the **[Class Suggestions Article](https://github.com/theiskaa/field_suggestion/wiki/Class-suggestions)**
```dart
List<UserModel> suggestionList = [
  UserModel(email: 'test@gmail.com', username: 'user1', password: '1234567'),
  UserModel(email: 'test1@gmail.com', username: 'user2', password: 'test123'),
  UserModel(email: 'test2@gmail.com', username: 'user3', password: 'test123')
];
```