# Prerequisites
- Python3 (and python3-pip)
- pip3 install gTTS --user
- pip3 install pandas --user
- pip3 install bokeh --user
# downgrade default tornado install to be compatible with boken 0.12.5
- pip3 install tornado==4.4.2 --user
- Ensure audio is directed to HDMI output:
```
  sudo nano /boot/config.txt
```
- ... and uncomment the following line:
```
    hdmi_drive=2
```

#Linux
- Ensure distro is up to date:
```
  sudo apt-get clean
  sudo apt-get autoremove
  sudo apt-get update
  sudo apt-get upgrade
```
- Ensure the alsa sound utilities are installed:
```
  sudo apt-get install alsa-utils
```
- ... and ensure that /etc/modules has the following line:
```
    snd_bcm2835
```

- Install mpg123 audio player:
```
  sudo apt-get install mpg123
```
(Per [RPi Text to Speech (Speech Synthesis) - eLinux.org](http://elinux.org/RPi_Text_to_Speech_(Speech_Synthesis)).)

#Windows
- Download and install [mpg123](https://www.mpg123.de) (static build)
