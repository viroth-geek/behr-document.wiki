## Project flavor

Before you run with flavor, please change app environment in file **AppEnvironment.dart**

``` dart
class AppEnvironment {

  static String baseProductionURL = "https://behr-platform.com";
  static String baseDevURL = "***";
  static String baseStageURL = "***";
  static String baseLocalURL = "***";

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

``` dart
flutter run --flavor production -t lib/main.dart : for production 
``` 

``` dart
flutter run --flavor stage -t lib/main.dart: for stage 
```

``` dart 
flutter run --flavor dev -t lib/main.dart: for dev
```

**for Ios without flavor**

``` dart
flutter run ios
```
**Build app bundle for Android**

``` dart
flutter build appbundle --no-shrink --flavor dev -t lib/main.dart
```
``` dart
flutter build appbundle --no-shrink --flavor stage -t lib/main.dart
```
``` dart
flutter build appbundle --no-shrink --flavor production -t lib/main.dart
```

**Build app bundle for iOS**

first, you need to run command 
```dart
flutter build iOS
```
then open project in Xcode and wait until indexing success. After that start to archive it.  That's it.