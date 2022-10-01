# valueController
```lua
local valueController = require "valueController"
```

Why is this library needed?

This library solves one of Blomm's problems. The problem is that you cannot exchange data between handlers due to the fact that for each new handler in the web folder, a new state of the Lua virtual machine is created that cannot simply interact with each other. Therefore, you need this library if you want to use global values.

P.S. All values are stored in RAM

## Tutorial

**Be sure to read [this](https://github.com/DiSay1/Blomma/wiki#getting-start) to get started!**

***

First, let's create 2 handler files. Let's name the files as follows: `create_page.lua` and `view_page.lua`.

`create_page.lua` **->**
```lua
local valueController = require "valueController"

options = {

}


function Handler(request)
    if request.method == "POST" then
        local data = request.getFormData({"post_id", "title", "text"})

        local pageData = {data.post_id, data.title, data.text}
        valueController.newValue(data.post_id, pageData)

        request.write("New post successfully created. postID = "..data.post_id)
    else
        request.write("Send please post request.")
    end
end
```
In this handler, we check if we have been sent a POST request. If this is it, then we get the data we need from the POST request. After that, we create a new value in memory using the valueController library. With the first argument, we set the key by which we want to access the information we need, with the second values we pass the actual information that we want to save.

`view_page.lua` **->**
```lua
local valueController = require "valueController"

options = {

}

function Handler(request)
    local postID = request.getQuery("postID")

    local post = valueController.getValue(postID)

    request.write(
        "<h1>Title: "..post[2].."</h1>\n"..
        "Description: "..post[3]
    )
end
```

In this handler, everything is even simpler.

Here we get the postID values as a QUERY parameter and then we use it as a key to dump the value we want.
***
Let's check how it works.

1. Launching our Blomma Server
 - Use the command `./blomma.exe` or `./blomma` if you are on Linux.

   ![image](https://user-images.githubusercontent.com/75474520/192095191-0c384559-6910-4c56-b4c1-262d24182aa7.png)

   Attention! If you get errors, don't forget to read [this](https://github.com/DiSay1/Blomma/wiki#getting-start)
2. We send a POST request. Personally, I will use CURL to send the request
 - `curl -X POST -d "post_id=1" -d "title=Hello world from Blomma Server!" -d "text=I'm alive!" localhost:8080/create_page.lua`
   
   ![image](https://user-images.githubusercontent.com/75474520/192095223-dadfbc83-eef0-4a1f-9cf6-23013873b680.png)
3. Open the browser and see the result
 - URL: `http://localhost:8080/view_page.lua?postID=1`

   ![image](https://user-images.githubusercontent.com/75474520/192095354-bb89ee92-863d-453f-9b16-cf23d559efa4.png)

## Fuctions

### valueController.newValue()
```lua
valueController.newValue("key", "data")
```
The function does not return anything. Takes 2 arguments. The first argument is the key of the value by which you will later access the value. The second argument is the actual value you want to store.

### valueController.getValue()
```lua
local value = valueController.getValue("key")
```
This function returns the previously stored value. It takes the key of the stored value as an argument. Returns in the data type in which the value was stored

### valueController.updateValue()
```lua
valueController.updateValue("key", "data")
```
The function was created for value updates. If the value has not been created, it will be created automatically. Has similar functionality as valueController.getValue()

P.S. The function was created for convenience, in fact it is the same as valueController.getValue(), only with different names.

### valueController.removeValue()
```lua
valueController.removeValue("key")
```

This function is designed to remove information you do not need from memory. Returns nothing. It takes the key of the value you don't need as an argument.

# json
```lua
local json = require "json"
```
Library for working with JSON

**To write this library, I used [gopher-json](https://github.com/layeh/gopher-json) sources**

## json.Decode("")
Used to decode a string into a table. Takes a string, returns a table

Usage:
```lua
str = '{"key", "value"}'

data = json.Decode(str)

print(data.key) -- Will output "value"
```

## json.Encode()
Used to encode a table into a string. Takes a table, returns a string

Usage:
```lua
data = {
    key = "value",
}

data = json.Encode(data)

print(data) -- Will output "{"key", "value"}"
```
