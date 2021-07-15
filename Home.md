Project flavor

1 - Run app for android and ios

`flutter run --flavor production -t lib/main.dart : for production`

`flutter run --flavor stage -t lib/main.dart: for stage`

`flutter run --flavor dev -t lib/main.dart: for dev`

@override
  Widget build(BuildContext context) {
    LanguageConfig languageConfig = LanguageWrapper.of(context);
    return Scaffold(
      appBar: BeHRAppBar.primaryAppBar(
          context: context,
          title: languageConfig.text("member_attendance"),
          onBackPress: () {
            Navigator.of(context).pop();
          },
      ),
    );
  }`

