Like this:
```
var objJSON = FadeJson.JsonValue.FromString("{\"name\":\"caser\",\"age\":100,\"is_human\":false,\"hobby\":[{\"eat\":true},{\"sleep\":false}]}");
if (!objJSON["is_human"].ValueOf()){
    Console.WriteLine(objJSON["name"].ValueOf() + " is " + objJSON["age"].ValueOf()+" years old");
}
```

want get the key-value's value?
you can use
```
jsonObject[_key].Value;//This may not work well for Int
```
or
```
jsonObject[_key].ValueOf();//recommend
```