PrBoom+ is a version of FreeDoom which is a project aiming to create open content for the free and open source software Doom engine. The project distributes three IWAD files: the two single-player campaigns named Freedoom: Phase 1 and Freedoom: Phase 2, and FreeDM, which contains a collection of deathmatch levels. PrBoom+ includes Freedoom: Phase 1 and Freedoom: Phase 2. 

![](https://media.discordapp.net/attachments/585956055503208611/588079959684153396/2019-06-11-195857_480x272_scrot.png?width=400&height=227)
![](https://media.discordapp.net/attachments/585956055503208611/588079964214001675/2019-06-11-195915_480x272_scrot.png?width=400&height=227)

## Install
```
# Install dependencies
sudo apt-get install libsdl1.2-dev libsdl-mixer1.2-dev libsdl-net1.2-dev

# Install PrBoom+
sudo apt-get install prboom

# Edit Key Configuration
sudo nano /home/chip/.prboom-plus/prboom-plus.cfg

# Find the section called "Prboom-plus key bindings". There are tons of bindings here, but I only edited these:
key_right                 0x3d
key_left                  0x30
key_up                    0xad
key_down                  0xaf
key_strafeleft            0xac
key_straferight           0xae
key_fire                  0x39
key_use                   0x31
key_speed                 0x12d
key_weapon1               0x71
key_weapon2               0x77
key_weapon3               0x65
key_weapon4               0x72
key_weapon5               0x74
key_weapon6               0x79
key_weapon7               0x75
key_weapon8               0x69
key_weapon9               0x6f

```

After this finishes, you can run by typing in `freedoom1` or `freedoom2`. Typing in `prboom` also works.