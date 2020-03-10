If you want to handle JSON type, it need to install `UiPath.Web.Activities` on Package manager.

### Read and set JSON file

* Make JSON file

test.json
```json
{
  "JField01" : "My JSON Test."
}
```

* Set `Read Text File` activity.
  * Fill json file to `filename` field.
  * Fill new variable `sJSON` to `output` field.
* Set `Deserialize JSON` activity.
  * Fill variable `sJSON` to `JsonString` field.
  * Fill new variable `joData` to `JsonObject` field.

Well, You may get JSON data.

* Set `Message Box` activity
  * Fill `joData("JField01").toString` to `Text` field.

