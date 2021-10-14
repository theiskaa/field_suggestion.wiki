That's another great feature of the `FieldSuggestion` widget. That you can control your `FieldSuggestion` widget externally. <br>
You just have to create a `BoxController` class then pass it to your `FieldSuggestion` widget:
```dart
final _boxController = BoxController();
```
And now we can pass it to our `FieldSuggestion` widget to control it. <br>
`BoxController` class has three methods:
- `close`: Closes suggestion box.
- `open`: Opens suggestion box.
- `refresh`: Refreshes suggestion box state

---

Here we just wrapped our `Scaffold` with `GestureDetector` to handle gestures on the screen.
And now we can close the box when we tap on the screen. (You can do it everywhere, where you used `FieldSuggestion` with `BoxController`).

<img src="https://raw.githubusercontent.com/theiskaa/field_suggestion/develop/example/assets/external-control.gif" align = "right" height = "400px">

```dart
 class ExternalControlExample extends StatelessWidget {
   final _textController = TextEditingController();
   final _boxController = BoxController();
 
   @override
   Widget build(BuildContext context) {
     return GestureDetector(
       onTap: () => _boxController.close(),
       child: Scaffold( 
         body: Center(
           child: FieldSuggestion(
             fieldDecoration: InputDecoration(
               hintText: 'Email', // optional
               labelText: 'Email' // optional
             ),
             suggestionList: [], // Your suggestions list here...
             boxController: _boxController,
             textController: _textController,
           ),
         ),
       ),
     );
   }
 }
```