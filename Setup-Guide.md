### How to Setup Bayshore Server on your Own Computer for WMMT6/6R (New Update)

### Requirements

Download

[All in One Runtimes](https://www.computerbase.de/downloads/systemtools/all-in-one-runtimes/)

[Node.js 16.16.0](https://nodejs.org/en/blog/release/v16.16.0) Some new versions do not support running server.

[PostgreSQL](https://www.postgresql.org/)

### Step -1: Back up your Wangan Midnight Maximum Tune 6/6R folder

Do this in case things go wrong.

### Step 0: Setting up development tools

### Node.js

Download and install **Node.js** once installed. Open a command prompt and type the command `npm i -g yarn` to install the Yarn package manager.

### Step 1: Download TeknoParrot + MaxiTerminal
[Download Maxi6 Own Server](https://mega.nz/file/4OJwmCQD#oKOjZcm-3OtMcmK55w_aaPvjnCaInMyehG4qwbgXHrw)
[Download Mirror Maxi6 Own Server](https://pixeldrain.com/u/fhTN4eWM)
or
[Download Maxi6R Own Server](https://mega.nz/file/VDhhnaLa#m1o8OvhaQXLd68lNunxPk77GtfhbNT3jyXy26l9_b3o)
[Download Mirror Maxi6R Own Server](https://pixeldrain.com/u/o4akpdMb)

Then extract the file

### Step 2: Setting Bayshore itself

Download Bayshore 6
[https://github.com/ProjectAsakura/Bayshore](https://github.com/ProjectAsakura/Bayshore)

or

Download Bayshore 6R
[https://github.com/kritbualad/Bayshore_6R_Legacy](https://github.com/kritbualad/Bayshore_6R_Legacy)

Press the green **Code** button, then press **Download ZIP**.

Clone Bayshore repository into a directory of your choice.
Afterwards, copy `config.example.json` to `config.json`, and open it in your favorite text editor.
Change its contents to match your environment.

### Example:

shopName/shopNickname : Your server name
serverIp : IPv4 Address check `CMD` > `ipconfig`
newCardsBanned : Default `0`

### Additional

Terminal Scratch

If you want to use Terminal Scratch continuously, find scratchEnabled and set the number 2.

"scratchEnabled": `1` to `2`


