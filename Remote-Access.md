<a href="https://micro-colocation.com"><img src="https://github.com/examesh/Micro-Colocation/raw/main/data/Logo1.blue.png" width="30%" height="30%"></a>


**[Micro-Colocation.com](https://micro-colocation.com) - Your green colocation for Raspberry, Jetson Nano and similar SBCs.**

<br>

The [Remote Access](https://micro-colocation.com/docs/what-is-remote-access-and-for-which-devices-is-the-option-available/) option of our green [Micro Colocation](https://micro-colocation.com) is based on serial line transmissions which you need to enable in your operating system. The following are the necessary steps for [Raspberry Pi OS](https://www.raspberrypi.com/software/):

<br>

## Enable Remote Access

```txt
$ sudo nano /boot/config.txt  # open editor and ...
...
# add this line to the beginning of file 
enable_uart=1
...
```

Please make sure that the file does not contain a second line where _uart_ might be disabled.

<br>

## nano Editor

Also **important** if your preferred editor is [nano](https://www.nano-editor.org/): The standard version [can cause problems](https://micro-colocation.com/docs/why-does-my-remote-access-login-seem-to-stop-working/) with Remote Access connections. Therefore we strongly recommend to install the tiny version additionally:

```txt
$ sudo apt install nano-tiny    # install stripped down version
```

And to set an alias to force nano-tiny for Remote Access connections:

```txt
# alias for root user
$ sudo nano /root/.profile      # open editor and ...
...
# add this line to the end of file 
env | egrep -q "^SSH_" || alias nano="nano-tiny"
```

Repeat the alias configuration for all users that will use the nano editor, e.g. for user pi:

```
# alias for pi user
$ sudo nano /home/pi/.profile
...  # see above
```

<br>

## More Information

Please read also [our documentation](https://micro-colocation.com/docs/what-is-remote-access-and-for-which-devices-is-the-option-available/) to become more familiar with the Remote Access option.
