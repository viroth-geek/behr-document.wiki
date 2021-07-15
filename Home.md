## Project flavor

Before you run with flavor, please change app environment in file **AppEnvironment.dart**

``` dart
class AppEnvironment {

  static String baseProductionURL = "https://behr-platform.com";
  static String baseDevURL = "http://54.254.80.76/dev/behr-web/src/public";
  static String baseStageURL = "http://54.254.80.76/stage/behr-web/src/public";
  static String baseLocalURL = "http://192.168.0.56:8000";

  static String googleMapURL = "https://www.google.com/maps/search/?api=1&query";
  static String googleIOSMapURL = "https://www.google.com/maps/@";

  String url = baseStageURL;
  int retryTime = 2;
  int retryInterval = 1;
  String refreshToken = "";
  int receiveTimeout = 300000;
  int connectTimeout = 300000;

}
```

### 1 - Run app for android and ios
**for android with flavor**

`flutter run --flavor production -t lib/main.dart : for production ` 

`flutter run --flavor stage -t lib/main.dart: for stage `

`flutter run --flavor dev -t lib/main.dart: for dev`

**for Ios without flavor**

`flutter run ios`

