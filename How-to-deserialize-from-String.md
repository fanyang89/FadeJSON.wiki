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
At .Net 3.5,"ValueOf()" will return an object,you should force convert to the value's real type.

And at .Net 4.0+,"ValueOf()" will return the value's real type straightly.