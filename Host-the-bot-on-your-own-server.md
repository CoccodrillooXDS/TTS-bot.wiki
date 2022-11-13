### **Host on your own server**

To host the bot on your own server, you will need to have admin/root access to the server to install packages.

#### **Install dependencies**

You will need:

* Python 3.8 or later
* pip or pip3
* ffmpeg

You can install them by running the following commands in the terminal:

**Debian-based:**
```
# apt update
# apt install python3 python3-pip ffmpeg git
```
**Arch-based:**
```
# pacman -Syu python python-pip ffmpeg git
```
On **Windows** just install Python from the [Python website](https://www.python.org/downloads/).

#### **Clone the repository**

You can clone the repository with the green button at the top of the GitHub page or by running the following command in the terminal:
```
$ git clone https://github.com/CoccodrillooXDS/TTS-bot.git
$ cd TTS-bot
```

#### **Install pip requirements**
```
$ pip3 install -r requirements.txt
```

#### **Export the TOKEN variable**

The bot grabs the token from Environment Variables. You can do this by running the following command in the terminal:
```
$ export TOKEN=<your token>
```

#### **Start the bot**

You can start the bot with the following command:
```
$ python3 bot.py
```


## **Invite the bot to your Discord server**

To add the bot to your server you will need to have the permission to **Manage Server**.
You will be able to add your bot using this link:

```https://discord.com/api/oauth2/authorize?client_id=<your-bot-client-id>&permissions=8&scope=applications.commands%20bot```

**NOTE**: you have to change the ```<your-bot-client-id>``` to your client id. You can get it from the [Discord Developer Portal](https://discord.com/developers/applications).