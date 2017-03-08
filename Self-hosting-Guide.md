⚠️ Warning: **DISABLE INLINE MODE** or the bot could die anytime.

# Preparation
1. Download Node.js, newest.
2. Download a release from [here](https://github.com/austinhuang0131/lydia/releases). Cloning the repo is not suggested. Also, it will NOT remind you to update, so check updates by yourself.
3. Unzip.

## Hosting on a local computer
🗒 Note: I am using Mac OSX which is UNIX. The windows procedure should be the same but if there is error please open an issue.

⚠️ Warning: Unless your process (Both ngrok and the bot) is always running without interruption, you have to do the preparation every time.

1. Get [ngrok](https://ngrok.com/download).
2. After you install it, open your terminal. You should be able to do `./ngrok http 8080` or `ngrok http 8080`.
3. You can see a URL: `https://(something).ngrok.io`. That is your tunnel address. Write it down. **Make sure it is https!!!**
4. Don't quit (Control-C)/close the ngrok process until you finished running your bot. You also need to ensure that your process will be kept when your computer goes asleep.

## Hosting remotely
I believe you should have the URL already. All you have to do is just write down the URL. **Make sure it is https!!!**

The script itself supports both OpenShift and normal SSHs (eg. Heroku), so you don't need to change the script itself.

You can also click one of the following buttons:

[![LAUNCH ON OpenShift](http://launch-shifter.rhcloud.com/launch/light/LAUNCH ON.svg)](https://openshift.redhat.com/app/console/application_type/custom?&cartridges[]=https://raw.githubusercontent.com/icflorescu/openshift-cartridge-nodejs/master/metadata/manifest.yml&initial_git_url=https://github.com/austinhuang0131/lydia-1.git&name=lydia)[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/austinhuang0131/lydia-1/)


# setup.json
⚠️ Warning: **If you are hosting on a local computer, since ngrok assigns you random address when you open it every time, you need to change as well.** Unless you paid ngrok for a reserved address, or you are hosting it remotely.
```json
{
    "telegram": "000000000:???????????????????????",
    "myid": 265228448,
    "kik_token": "?????????-?????????",
    "kik_username": "example_bot",
    "kik_url": "",
    "bitly_token": "",
    "ibsearch": "",
    "pixiv_username": "",
    "pixiv_password": "",
    "truthanddare": "",
    "imgur": "",
    "yelp": {
	"clientId": "",
	"clientSecret": ""
    }
}
```
## Telegram
The Telegram bot token can be acquired from [@BotFather](http://telegram.me/botfather). Disable Telegram bot by replacing it with `""`.

## MyID
Your ID can be acquired from [@userinfobot](http://telegram.me/userinfobot). Used to identify the owner. This is required if you are running the Telegram bot. Please input it as a number, not a string.
```json
"wrong": "265228448",
"right": 265228448,
```

## Kik
The Kik bot token can be acquired from [Kik Developers](http://dev.kik.com). Disable Kik bot by replacing it with `""`.

For the `kik_name`, just input your bot's username, not the display name.

For the `kik_url`, input your webhook address in the preparation chapter.

## Bitly_Token
A Bitly token can be acquired from [Bitly website](https://bitly.com/a/oauth_apps). REQUIRED. IT IS NOT DIFFICULT.

## ibsearch
An IbSearch token can be acquired from [IbSearch.xxx](https://ibsearch.xxx/api/). It seems to be not required but...
> Requests without API key can be done once in 3 seconds from one IP. Requests with (free) API key can be done each second per IP.

## Pixiv
[Register a Pixiv account](http://pixiv.net) and input your username and password. Leave them empty (`""`) to disable pixiv commands.

## Truth and Dare
Go [here](https://discord.gg/QCkgh9H) and say you are introduced by austinhuang0131 and you are going to use the API on a Telegram/Kik bot. You should also leave an email. *He* will give you the password which you will fill in here.

If he rejects, just delete the truth and dare parts from the script.

## Imgur
Your imgur client ID. Get one [here](https://imgur.com/account/settings/apps). Your client secret is unnecessary.

## Flickr
Your flickr API key. Get one [here](https://www.flickr.com/services/apps/create/apply/) (Non-Commercial, right?). Your client secret is unnecessary.

## Yelp
Your Yelp fusion (v3) application credentials.

# Then?
```
$ cd ./path/to/lydia
$ npm install
(Should be no error)
$ npm start
```