```
var objJSON = FadeJson.JsonValue.FromString("{\"name\":\"caser\",\"age\":100,\"is_human\":false,\"hobby\":[{\"eat\":true},{\"sleep\":false}]}");
if (!objJSON["is_human"].ValueOf()){
    Console.WriteLine(objJSON["name"].ValueOf() + " is " + objJSON["age"].ValueOf()+" years old");
}
```