Welcome to the Blomma wiki!

**I recommend reading in this order:**
 - [Getting start](https://github.com/DiSay1/Blomma/wiki#getting-start)
 - [Web & Static folder](https://github.com/DiSay1/Blomma/wiki/Web-&-Static-folder)
 - [Basic](https://github.com/DiSay1/Blomma/wiki/Basic)
 - [Standart Library](https://github.com/DiSay1/Blomma/wiki/Standart-Library)

# Getting start
***

We use [gopher-lua](https://github.com/yuin/gopher-lua) as the Lua virtual machine. Perhaps you can use its functionality to write projects, but I do not guarantee 100% roboticity.

**It is assumed that you already have Golang 1.18+ installed.**

1. Copy the repository.
 - `$ git clone https://github.com/DiSay1/Blomma.git`
2. Go to the source folder.
 - `$ cd Blomma`
3. Compiling sources.
 - `$ go build -o .\bin\blomma.exe` or `$ go build -o ./bin/blomma` if you are on Linux
4. Go to the folder with the binary.
 - `$ cd .\bin\`
5. Create 'web' and 'static' folders
 - What is the "web" folder?
> This folder is needed to store Lua scripts. New script in this folder = new path and its new handler. More details [here](https://github.com/DiSay1/Blomma/wiki/Web-&-Static-folder)
 - What is the "static" folder?
> This folder is needed to store media files, etc. lua files don't work here because every file here is returned as a download file.

> `$ mkdir web` & `$ mkdir static`
6. You can put favicon.ico into the static folder if you want to use Blomma to write websites. Now in the web folder, create an index.lua file.
7. Place the following code in the index.lua file:
 ```lua
-- Handler options
options = {
    Address = "/", -- Web path
}

-- Function called on HTTP request
function Handler (request)
    -- Write values from Query parameters
    local value = request.getQuery("value")
    
    -- Displaying the values
    request.write(value)
end
```
8. Go to the previously created bin folder and run our binary.
 - `$ .\blomma.exe` or `$ ./blomma` if you are on Linux
9. Open a browser and navigate to `localhost:8080/`
 ![image](https://user-images.githubusercontent.com/75474520/191565205-c208eb91-bcc2-4476-bc63-5b4db2a77b24.png)
