### This will show how plugin works in flutter application

In file `kontakt_beacon/blob/master/lib/kontakt_beacon.dart`, there is a function called `setupEventListener()`. This function is used for listen stream data from native by flutter ** bridge ** ( bridge is the way how native and hybrid can be connected each other ).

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
      });
    } on PlatformException catch (e) {
      throw FlutterError(e.message);
    } catch(e) {
      print("error ${e}");
    }
  }
```

We encode from stream event to object called
