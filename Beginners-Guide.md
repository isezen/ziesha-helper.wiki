# ziesha-helper wiki
***
Ziesha helper is a free to use tool written for the purpose of understanding how to install, run and manage a Ziesha system. 
This tool also let you do the following: 

* Install bazuka, uzi-miner, zoro and uzi-pool
* Start/stop Ziesha system
* Get reports about your system performance
* Restart your system if error occurs 

# How to install
***
Copy and paste in terminal the steps in this documentation to install. 
Note: In some cases, a manual adjustment is required to continue the installation process.

`curl -s https://raw.githubusercontent.com/isezen/ziesha-helper/main/ziesha | bash && . ~/.profile`

# Ziesha Commands
***
 ```
Ziesha-helper v0.1

COMMANDS:
install    > Install a Ziesha tool
remove     > Remove/uninstall a Ziesha tool
init       > Initialize bazuka
update     > Update a Ziesha tool
run        > Run selected tool
reset      > Reset bazuka and wallet
start      > Start a service
stop       > Stop a service
restart    > Restart a service
status     > Show status
list       > List installed tools
log        > Show log of a Ziesha tool
set        > Set a variable
get        > Get a variable
download   > Download zoro dat files
summary    > Show summary

OPTIONS:
-h | --help    > Shows this message
-v | --version > Show Ziesha Helper version

EXAMPLES: 
$ ziesha install bazuka
$ ziesha remove zoro
$ ziesha set discord-handle MYHANDLE
$ ziesha start uzi-pool
```
To get detailed Information about each cmd: `ziesha COMMAND -h`.
To Install Ziesha tool: `ziesha install -h`

# Lets Begin with installation of Rust
***
After installing Ziesha helper, Copy and paste the following command: 
```
ziesha install rust
```

# Install Bazuka
***
Copy and paste $ `ziesha install bazuka`. This command will download required source files from github. Manually save them under .`local/ziesha/bazuka` folder and compile using rust toolchain.

# Start Bazuka
***
To start Bazuka, you need to manually enter your discord username. This will allow you track your bazuka node. For example:
```
ziesha set --discord-handle ABCD#1234
```
Once successfull, you will need to `init` your Bazuka Environment. Note this few things: 
* `NETWORK_NAME`is your testnet network name 
* `X.X.X.X`is your bootstrap IP address
* `YOUR MNEMONIC WORDS` is your previous mnemonics.
To continue, copy and paste $
```
ziesha init --network NETWORK_NAME --bootstrap X.X.X.X:8765 --mnemonic "YOUR MNEMONIC WORDS"
```
If this is your first time setting up a bazuka node, bazuka will give your mnemonics after initialization. Don't forget to save them ;)-

# Start or remove screen
***
To open a screen, copy and paste: 
```
screen -S bazuka
```
To start the node, copy and paste: 
```
bazuka node start
```
To remove a screen, first use the $ :
```
screen -ls
```
`screen -ls` will show you the list of screens opened which after you can choose to close them by using the $ :
```
screen -r -----.bazuka
```
Note: You have will have to manually replace ----- with your screen number which you got from $ `screen -ls`. Example will be:
```
screen -ls
screen -r 63086.bazuka
exit
```

# Change Network Name
***
During the testnet phase, there might be multiple upgrades that will require you to change the Network Name. To Change the network name, copy and paste the $ below. 
```
ziesha set --network NEW_NETWORK_NAME
```
Then start bazuka. Note that you can also see logs by using the $ below: 
```
ziesha start bazuka
ziesha log bazuka
```
After you see logs, you will need to `CTRL+C` to close the log screen.
 
You can see the report of your bazuka node by using the $ :
```
watch -c "ziesha summary"
```

# Lets Start Uzi-Miner
***
If you want to mine in Ziesha network then you are required to run Uzi-miner. To begin, use the $ below to install uzi-miner.
```
ziesha install uzi-miner 
```
Once installation is complete, you need to set variables for uzi-miner. You can define number of CPU threads by $ `nthreads` and access token required by the pool $ `pool-token`. 
```
ziesha set --nthreads 1
ziesha set --pool-token MUsYPsZiLnpKqM1ykc6bTZypv3KX5i
```
After setting up those options, you can start mining by using the $ below. Also you can see logs output, and don’t forget to quit log output screen. 
```
ziesha start uzi-miner
ziesha log uzi-miner
CTRL+C
```

# Written with love 
```
Original creator > Razor
Discord          > Razor` Prev. "Chess-Right"#4208
Telegram         > razor8901

         ^_^







