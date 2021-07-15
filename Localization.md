Localization is the way to change app language in real time.

Just look at file in path `root/assets/i18n`.
There are 2 files stand for `en.json` and `kh.json`

In each file, they have key and value like this:

en.json

``` json
{
  "requested": "Requested",
  "result": "Result"
}
```

kh.json

``` json
{
  "requested": "បានស្នើសុំ",
  "result": "លទ្ធផល"
}
```

I/f you wanna add more languages, just create new file `.json` and add key and value the same `kh.json and en.json` is enough.

Changing localize can be done like this, just look at file named `root/views/setting/language_view.dart`

``` dart

TextButton(
    onPressed: () {
       LanguageWrapper.updateLocale(context, "en");
       AppSharePreference().writeLanguage(Constant.en);
    },
    child: Text("Change to English"),
),

```

``` dart

TextButton(
    onPressed: () {
       LanguageWrapper.updateLocale(context, "kh");
       AppSharePreference().writeLanguage(Constant.kh);
    },
    child: Text("Change to Khmer"),
),

```



**Note** *
* you need to name it as file's name: Example `indonesia.json` this line of code must be like this 
   ``` dart 
   LanguageWrapper.updateLocale(context, "kh")
   ```
* After update locale, don't forget to save into local share preference too.
* When opening app again, we check localize and set to locale