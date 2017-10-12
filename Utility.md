## Bitly ![Telegram](https://upload.wikimedia.org/wikipedia/commons/thumb/8/82/Telegram_logo.svg/24px-Telegram_logo.svg.png)
Create/Expand a Bitly link. Does not support custom link names (which is only available on the website).

### Create
* Command Entry: `/bitly shorten <URL>`
* Keyboard Entry: Menu => Utility => Bitly => Make a Bitly link

### Expand
* Command Entry: `/bitly expand <URL>`
* Keyboard Entry: Menu => Utility => Bitly => Expand a Bitly link

## Gyazo ![Telegram](https://upload.wikimedia.org/wikipedia/commons/thumb/8/82/Telegram_logo.svg/24px-Telegram_logo.svg.png)
Upload an image to Gyazo. You can just upload it or paste the direct link to the image.

**For Telegram users only: WARNING!!! When you upload it, it is very very important to send it as an image, not a file.** According to the API manual, bots should be able to extract the document from your attachment. However, it just keeps saying "Not an image" when it is actually an image file! If you have a solution, please send a pull request.

* Command Entry: `/gyazo` (Will ask you for the URL/Image)
* Keyboard Entry: Menu => Utility => Gyazo

## Minecraft ![Telegram](https://upload.wikimedia.org/wikipedia/commons/thumb/8/82/Telegram_logo.svg/24px-Telegram_logo.svg.png)
You can check information about a user or a server.

### Server
* Command Entry: `/mcserver <Address>`
* Keyboard Entry: Menu => Utility => Minecraft Server

Will show you the occupancy, ping time and the server icon.

### User
* Command Entry: `/mcuser <Username/UUID>`
* Keyboard Entry: Menu => Utility => Minecraft User

Will show you the username (Including historical ones), UUID, skin pictures, and global ban records.

## Pastebin ![Telegram](https://upload.wikimedia.org/wikipedia/commons/thumb/8/82/Telegram_logo.svg/24px-Telegram_logo.svg.png)
* Command Entry: `/paste <Content>`
* Keyboard Entry: Menu => Utility => Pastebin

Paste provided content to Pastebin.com.

## Yelp ![Telegram](https://upload.wikimedia.org/wikipedia/commons/thumb/8/82/Telegram_logo.svg/24px-Telegram_logo.svg.png)
There are two parts:
### Search
* Keyboard Entry Only: Menu => Utility => Yelp

Gives you first 10 best matches with their address, rating, and command to view details.

### Detail
* Command Entry Only: `/yelp <Business-ID>`

Using the view detail command given in the search function, it gives you address, telephone, opening times, rating, price level and link to yelp.