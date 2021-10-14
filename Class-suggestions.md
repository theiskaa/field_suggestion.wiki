**You can also resume using Object-Oriented-Programing with the `FieldSuggestion` widget.**

We create an object class `UserModel`, that we use it in the `suggestionList`.
But don't forget; your object class must have a method called `toJson` to generate a JSON copy of your object class. <br>
To add a method that creates `Map<String, dynamic>` from the object class.

```dart
class UserModel {
  final String? email;
  final String? username;
  final String? password;

  const UserModel({this.email, this.username, this.password});

  // If we wanna use this model class into FieldSuggestion,
  // then we must to have toJson method. Like that:
  Map<String, dynamic> toJson() => {
        'email': this.email,
        'username': this.username,
        'password': this.password,
      };
}
```
If we gave a `userSuggestions` which is `List<UserModel>`. 
Then we must add the `searchBy` property or create our own searching functionality, you can do it by providing `customSearch` property.

Our model has *email*, *username*, and *password*, right? So then we can implement `searchBy` property like: <br>
`searchBy: ['email']` or `searchBy: ['email', 'username']`. <br>
Or if we want to provide our searching style then we can add:
```dart
customSearch: (item, input) {
    return item.email.toString().contains(input);
},
```



<img src="https://raw.githubusercontent.com/theiskaa/field_suggestion/develop/example/assets/obj-list.gif" align = "right" height = "300px">

```dart

FieldSuggestion(
  fieldDecoration: InputDecoration(
    hintText: 'Email', // optional
    labelText: 'Email' // optional
  ),
  // If y're using list where are classes,
  // Don't forget adding search by property.
  // Or use [customSearch] property to implement custom searching functionality.
  //
  // customSearch: (item, input) {
  //   return item.email.toString().contains(input);
  // },
  searchBy: ['email', 'username'],
  // If you're using default suggestion item widgets
  // then title will be searchBy property's first value.
  boxController: thirdBoxController,
  textController: thirdTextController,
  suggestionList: userSuggestions,
  onItemSelected: (value) {
    // The field suggestion needs toJson mehtod inside your model right?
    // So that's mean it converts your model to json.
    // Then the output has to be JSON (Map). So now we can get our value's email.
    print(value['username']);
  },
),
``