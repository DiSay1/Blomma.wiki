Welcome to the Blomma wiki!

**I recommend reading in this order:**
 - [Getting start](https://github.com/DiSay1/Blomma/wiki#getting-start)
 - [Web & Static folder](https://github.com/DiSay1/Blomma/wiki/Web-&-Static-folder)
 - [Config](https://github.com/DiSay1/Blomma/wiki/Config)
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
 - `$ cd ./bin/`
5. Run the binary
 - `$ .\blomma.exe` or `$ ./blomma` if you are on Linux
6. Go to config
 - We find the item "dev_mode" there and set it to true.
```toml
dev_mode = true

[SSL]
  cert_file = ""
  key_file = ""
  ssl = false

[server]
  address = ""
  port = 8080
```
7. Reboot the server
 - Press enter and enter the command from point 5 again
8. Check if the `web` folder contains the `index.lua` file
 - Its content should be like this:
```lua
-- Handler Options
options = {
    Address = "/", -- Web path to handler
}

-- Function called on request
function Handler (request)
    -- Outputting the values of the desired variable
    request.write("Hello world!")
end
```
9. If your server is running, go to the browser for the address shown when the server started. Usually this is `localhost:8080`
 - On the displayed page, you should have the word `Hello World` displayed
![image](https://user-images.githubusercontent.com/75474520/192141748-97cf86ae-779c-4c01-a251-6e3286cac892.png)

10. Let's create another handler.
 - In the folder `./web` create a file `value.lua`
11. And put the following code in it:
```lua
-- Handler options
options = {
    Address = "/value", -- Web path
}

-- Function called on HTTP request
function Handler (request)
    -- Write values from Query parameters
    local value = request.getQuery("value")
    
    -- Displaying the values
    request.write(value)
end
```
12. Reboot the server, you already know how to do it
13. If you have not closed the browser yet, open the path `http://localhost:8080/value?value=Dynamic Hello World` there
![image](https://user-images.githubusercontent.com/75474520/192141687-0043009d-8a56-4390-9746-eb43a70557da.png)

For more understanding, I recommend reading: [Web & Static folder](https://github.com/DiSay1/Blomma/wiki/Web-&-Static-folder) & [Basic](https://github.com/DiSay1/Blomma/wiki/Basic)
