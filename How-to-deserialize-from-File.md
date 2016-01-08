Hypothesis the "test.json" content like this:
```
{
    "name":"caser",
    "age":100,
    "is_human":false,
    "hobby":[
        {"eat":true},
        {"sleep":false}
    ]
}
```
You can read file to String:
```
String strPath=System.Environment.CurrentDirectory;//app.exe's directory
String strFileContent=System.IO.File.ReadAllText(strPath+"\\test.json");
var objJSON = FadeJson.JsonValue.FromString(strFileContent);
if (!objJSON["is_human"].ValueOf()){
    Console.WriteLine(objJSON["name"].ValueOf() + " is " + objJSON["age"].ValueOf()+" years old");
}
```
Get more at [https://github.com/YangFan789/FadeJson/wiki/How-to-deserialize-from-String](How to deserialize from String).

But FadeJson has can deserialize from file:
```
String strPath=System.Environment.CurrentDirectory;//app.exe's directory
var objJSON = FadeJson.JsonValue.FromFile(strPath+"\\test.json");
if (!objJSON["is_human"].ValueOf()){
    Console.WriteLine(objJSON["name"].ValueOf() + " is " + objJSON["age"].ValueOf()+" years old");
}
```

Actually,i like read content from File then deserialize it,because it's only read file once.