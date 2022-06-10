### **Host on [Heroku](https://www.heroku.com)**

You will need to have an account on [Heroku](https://www.heroku.com) and on [IBM Cloud](https://cloud.ibm.com/registration) websites.
You will need an IBM Cloud account to store all server configurations because Heroku automatically deletes them. 

#### **Create an IBM Cloud account**

Once you have an account on [IBM Cloud](https://cloud.ibm.com/registration), you will see a similar page:

![IBM Cloud](https://github.com/CoccodrillooXDS/TTS-bot/blob/master/assets/001-Heroku.png)

#### **Create a Cloud Object Storage Instance**

Click on the "**Create resource**"" button on the top right of the page

You will now see a page with a catalog of available resources:

![Create resource](https://github.com/CoccodrillooXDS/TTS-bot/blob/master/assets/002-Heroku.png)

In the search bar, type "**Object Storage**" and click it. You will now see a similar page:

![Object Storage](https://github.com/CoccodrillooXDS/TTS-bot/blob/master/assets/003-Heroku.png)

Leave everything as default, except for the "**Service name**" field if you want to change it, and click "**Create**".

It should now open this page:

![Object Storage](https://github.com/CoccodrillooXDS/TTS-bot/blob/master/assets/004-Heroku.png)

If it doesn't open, click [this link](https://cloud.ibm.com/objectstorage) to open it.

#### **Create IBM Cloud credentials**

On the last page, click "**Service credentials**". You will now see a similar page:

![Service credentials](https://github.com/CoccodrillooXDS/TTS-bot/blob/master/assets/005-Heroku.png)

Now click on "**New credential**" and if you want to change the name, do it. Keep the role as "**Writer**" and click "**Add**"

You will now see the new entry, click the copy button:

![Service credentials](https://github.com/CoccodrillooXDS/TTS-bot/blob/master/assets/006-Heroku.png)

Now, open Notepad and paste what you just copied

![Notepad](https://github.com/CoccodrillooXDS/TTS-bot/blob/master/assets/007-Heroku.png)

Copy somewhere safe (with the Discord bot token) the "apikey" and "resource_instance_id" values. **You will need these later**.

Open the link of ["endpoints"](https://control.cloud-object-storage.cloud.ibm.com/v2/endpoints) with a browser like *Firefox*

![Endpoints](https://github.com/CoccodrillooXDS/TTS-bot/blob/master/assets/008-Heroku.png)

Choose a public endpoint server and save it with the other values you saved before.

#### **Deploying the bot to Heroku**

Click on the "**Deploy to Heroku**" button at the top of the page or here:

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)

Login to your Heroku account. You will see a similar page:

![Deploy a new app on Heroku](https://github.com/CoccodrillooXDS/TTS-bot/blob/master/assets/009-Heroku.png)

Choose an app name and a region.

Then, clear all the Config Vars variables and put the ones you saved before.

Finally, click "**Deploy App**"


## **Invite the bot to your Discord server**

To add the bot to your server you will need to have the permission to **Manage Server**.
You will be able to add your bot using this link:

```https://discord.com/api/oauth2/authorize?client_id=<your-bot-client-id>&permissions=8&scope=applications.commands%20bot```

**NOTE**: you have to change the ```<your-bot-client-id>``` to your client id. You can get it from the [Discord Developer Portal](https://discord.com/developers/applications).