### This will show how plugin works in flutter application

### In library ⚖️ (`Andorid`)

Look at a file located at `kontakt_beacon/blob/master/lib/kontakt_beacon.dart`, there is a function called `setupEventListener()`. This function is used for listen stream data from native by flutter ** bridge ** ( bridge is the way how native and hybrid can be connected each other ).

```dart 
  MethodChannel _channel = MethodChannel('vaifat.planb.kontakt_beacon/methodChannel');
  EventChannel _eventChannel = EventChannel('vaifat.planb.kontakt_beacon/eventChannel');
  StreamController<String> event = StreamController.broadcast();

  void setupEventListener() {

    try {
      _eventChannel.receiveBroadcastStream(['beaconStatus', 'applicationState']).listen((dynamic event) {
        event.add(event.toString());
      }, onError: (dynamic error) {
        print("error $error");
      }, onDone: () {
        print("on done");
      });``````
    } on PlatformException catch (e) {
      throw FlutterError(e.message);
    } catch(e) {
      print("error ${e}");
    }
  }
```
### In library ⚖️ (`iOS`)
In iOS document is working...

you can print to see the data.

### In flutter application 📱

Look at file `lib/view/home/rst_home_view.dart` 

**step**
1. First, you need init beacon `unique_id`, `namespace_id`, and `instance_id` and send it plugin then plug in will send to native code

`setupBeacon()` is a function to init and start Kontakt native lib 
```dart
void setupBeacon({BuildContext context}) async{
  beaconList.forEach((element) {
    var beacon = Beacon(element.uniqueId, element.namespaceId, element.instanceId);
    startBeaconMonitoring(beacon);
  });

  if(Platform.isAndroid) {
    await KontaktBeacon.shared.scanning();
  }
}
```
2. Second, after initialize beacon, application will monitor the callback value in function 

`startBeaconMonitoring(Beacon beacon)` is a function to trigger application listen to streaming
```dart
void startBeaconMonitoring(Beacon beacon) async {
  try {
    await KontaktBeacon.shared.startEddystoneMonitoring(beacon);
  } catch (e) {
  }
}
```
3. Third, listen to streaming callback. In `initState()` we have function called `setUpEventListener({BuildContext context})`

in `setUpEventListener({BuildContext context})`, you'll see these lines of code
```dart 
KontaktBeacon.shared.testEvent.stream.listen((event) {
  if(Platform.isAndroid) {
    kontaktBeaconEvents.clear();
  }
  List<dynamic> json = jsonDecode(event.toString()) ;
  json.forEach((element) {
    KontaktBeaconEvent beacon = KontaktBeaconEvent.fromJson(element);
    kontaktBeaconEvents.add(beacon);
  });
  if(kontaktBeaconEvents.where((element) =>( element.beacon.status == Constant.didEnter ||  element.beacon.status == Constant.didMonitor)).length > 0) {
    shouldSwipeButton(event: event, workingSchedule: workingSchedule, context: context);
  } else {
    shouldSwipeButton(event: null, workingSchedule: workingSchedule, context: context);
  }
});
```
In above shows how to stream data from plug in.