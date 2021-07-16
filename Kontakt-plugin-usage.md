### This will show how plugin works in flutter application

### In library ⚖️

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
      });
    } on PlatformException catch (e) {
      throw FlutterError(e.message);
    } catch(e) {
      print("error ${e}");
    }
  }
```

you can print to see the data.

### In flutter application 📱

Look at file `rst_home_view.dart` 

**step**
1. First, you need init beacon unique_id, namespace_id, and  and send it plugin then plug in will send to native code
