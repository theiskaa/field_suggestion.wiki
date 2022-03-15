First thing first, we need a text editing controller for our field to actively pass the changes into `FieldSuggestion` widget from outside.
In background, FieldSuggesiton listens to text editing controller and generates suggestions by defined search algorithm, appropriate to your input.
```dart
final textEditingController = TextEditingController();
```

The second required parameter is the suggestions list. Which could be any type.
```dart
List<UserModel> suggestions = [
  UserModel(email: 'test@gmail.com', username: 'user1', password: 't1234567'),
  UserModel(email: 'test1@gmail.com', username: 'user2', password: 't2345678'),
  UserModel(email: 'test2@gmail.com', username: 'user3', password: 't3456789')
];
```
