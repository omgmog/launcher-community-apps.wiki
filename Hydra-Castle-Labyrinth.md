Install instructions based on [these instructions](https://github.com/ptitSeb/hydracastlelabyrinth/blob/master/README.md)

![](https://cdn.discordapp.com/attachments/585956055503208611/586677547685904394/2019-06-07-230534_480x272_scrot.png)
![](https://cdn.discordapp.com/attachments/585956055503208611/586677551510847489/2019-06-07-230557_480x272_scrot.png)

## Install
```
# Install dependencies
sudo apt install libsdl-dev libsdl-mixer1.2-dev cmake

# Make sure we have the Games directory
mkdir -p /home/chip/Games
cd /home/chip/Games

# Clone the hydracastlelabyrinth repo
git clone https://github.com/ptitSeb/hydracastlelabyrinth.git

# Ente the directory
cd hydracastlelabyrinth

# Built it
cmake .
make
```