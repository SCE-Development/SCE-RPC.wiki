# Talking to the sign via Core-v4
Below is an architecture diagram on how we can control the sign from the website.
[![How Website Talks to LED Sign](https://user-images.githubusercontent.com/36345325/88826608-cab1f980-d17d-11ea-8c36-a9896dc3343f.png)](https://media.discordapp.net/attachments/627578785583333387/738070557957816340/How_Website_Talks_to_LED_Sign.png)

# How to set up the sign to run
## You will need:
- An ethernet cable
- A keyboard
- A monitor
- A mouse
- The LED sign

## 1: Plugging Everything in
1. Take the Ethernet cord and plug one end into the pi and the other into your router or ethernet port that you can find in ENGR 294.
1. Ensure that the pi has the black power cord plugged into it.
1. Take the black power cord and plug it into an outlet. The pi should light up.
1. Plug the keyboard and mouse into the USB ports of the pi and connect a monitor via HDMI to the pi.

If you have done the above step correctly, you should see an output on the screen like:
<img src="https://raspberrytips.com/wp-content/uploads/2020/03/raspberry-pi-not-booting.jpg" alt="loading screen" width="700"/>
### or
<img src="https://i.ytimg.com/vi/0EkPZ7hgiiE/maxresdefault.jpg" alt="desktop" width="700"/>

## 2: Interacting with the pi
1. Open a terminal on the pi
1. Run the command `ifconfig` and take note of the IP address of the pi (see below)
![image](https://media.discordapp.net/attachments/682337710173585419/741011136585007264/image0.jpg)
1. Doing `ls`, we should see a directory with a name like `sce-led-sign`.
1. `cd` into it, and doing it again we should see a file called `led_sign_server.py`
1. Run the file with `sudo python3 led_sign_server.py`. You should see something like
```
Started server. Listening on port <port number>
```

## Connecting to the sign via SCE code
1. With the IP address of the pi, modify the `LED_SIGN_IP` field in `client/config/config.js` to contain the address in quotes. (**Hint:** make a copy of [`client/config/config.example.js`](https://github.com/SCE-Development/SCE-RPC/blob/master/client/config/config.example.js) if you haven't already.
1. In your `SCE-RPC` folder, run the API with `npm start`.
1. You should now be able to talk to the sign via `Core-v4` when you run the website fully (see [these steps](https://github.com/SCE-Development/Core-v4/wiki/Getting-Started#frontend-backend-and-mongodb))
