In the whole app, we use MVVM architecture.

**MVVM** included:

`M: Model` stand for model class for mapping fields form network

`V: View` stand for screen to display data, user action

`VM: View Model` for business login, function

Work flow for MVVM architecture

![work flow](https://s3.ap-south-1.amazonaws.com/mindorks-server-uploads/mvvm.png)



This **example** will show how to implement real work with provider and using `MVVM` architecture

**home_view.dart**

``` dart

class Home extends StatefulWidget {
  const Home({Key? key}) : super(key: key);

  @override
  _HomeState createState() => _HomeState();
}

class _HomeState extends State<Home> {
  late HomeViewModel? homeViewModel;

  @override
  void initState(){
    WidgetsBinding.instance!.addPostFrameCallback((_) async{
      homeViewModel = Provider.of<HomeViewModel>(context, listen: false);
    });
    super.initState();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
        appBar: AppBar(),
        body: Center(
          child: Container(
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              crossAxisAlignment: CrossAxisAlignment.center,
              children: [
                Selector<HomeViewModel, int>(
                  selector: (context, viewModel) => viewModel.counter,
                  builder: (_, value, __) {
                    return Text("count $value");
                  },
                ),
                TextButton(
                  onPressed: () {
                    homeViewModel?.increase();
                  },
                  child: Text("Increase"),
                ),
                TextButton(
                  onPressed: () {
                    homeViewModel?.decrease();
                  },
                  child: Text("decrease"),
                ),
              ],
            ),
          ),
        ),
     );
  }
}
```

`view_model.dart`

```dart

class HomeViewModel extends ChangeNotifier{

  int _counter = 0;
  String name = "";

  int get counter => _counter;
  set counter(int value) {
    _counter = value;
    notifyListeners();
  }

  void increase() {
    counter++;
  }

  void decrease() {
    counter--;
  }
}

```

We create function `increase()` and `decrease()` in `HomeViewModel.dart` to take action all business logics.
`HomeView.dart` is only for view the data. `HomeView.dart` uses `selector` from provider lib to select the specific type of data. look at this :
  
```dart
class Home extends StatefulWidget {
  const Home({Key? key}) : super(key: key);

  @override
  _HomeState createState() => _HomeState();
}

class _HomeState extends State<Home> {
  late HomeViewModel? homeViewModel;

@override
void initState(){
  WidgetsBinding.instance!.addPostFrameCallback((_) async{
    homeViewModel = Provider.of<HomeViewModel>(context, listen: false);
    await homeViewModel?.getUser();
  });
  super.initState();
}

@override
Widget build(BuildContext context) {
  return Scaffold(
      appBar: AppBar(),
      body: Center(
        child: Container(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            crossAxisAlignment: CrossAxisAlignment.center,
            children: [
              Selector<HomeViewModel, int>(
                selector: (context, viewModel) => viewModel.counter,
                builder: (_, value, __) {
                  return Text("count $value");
                },
              ),
              TextButton(
                onPressed: () {
                  homeViewModel?.increase();
                },
                child: Text("Increase"),
              ),
              TextButton(
                onPressed: () {
                  homeViewModel?.decrease();
                },
                child: Text("decrease"),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```
`viewModel.counter` is selected, so value is gonna be `int` type, `Selector<HomeViewModel, int>(` define the type data.