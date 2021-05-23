---
tags: github
title: How to set up Wiki Search bot
description: A step-by-step guide for setting up wiki search bot
---
# Requirements for environment variables

```bash
GITBOOK_TOKEN
GITBOOK_API_URL
TOKEN
GITBOOK_SPACE_ID
PUBLIC_KEY
```

These environment variables are needed.

`TOKEN` and `PUBLIC_KEY` can be obtained from Discord Developer Portal

---

# Setting up Discord Developer Portal

### Creating the Discord Slash Command Bot

- Head over to [Discord Developer Portal](https://discord.com/developers/applications)
- Click on **New Application** on top right, next to your profile pic.

  ![](https://i.imgur.com/EQjiM9E.png)

- Give the application a name of your choice

  ![](https://i.imgur.com/P7tpBjn.png)
  
  Click **Create**
  
- Once it's been created, you should see an interface like this. 
  ![](https://i.imgur.com/TTvnzOj.png)

  Logo would vary depending on name you've chosen for your application.

  Optionally, you can opt for adding a logo, which would show up in Discord when you add your bot.

- In the left pane, click on **Bot**

  ![](https://i.imgur.com/lZ8w20L.png)

- In the right pane, click on **Add Bot**.
  
  
  ![](https://i.imgur.com/dPfNZ5r.png) 

   A new bot would be created, tied to your Discord Application.

### Inviting the Bot to Your Discord Server

It's best to create a fresh new server in Discord, to test out your bot in isolation, before inviting it into a popular server.

Make sure the server you're inviting your bot to, you've permission to invite a bot in the first place.

This would generally mean you're the owner of the server, or a moderator / admin for the community.

- Go to **OAuth2** in left pane

- In the right pane, scroll down to the bottom section, **OAuth2 URL Generator**.
  
  ![](https://i.imgur.com/QCx0R5Y.png)

  Select these two _scopes_ as shown above:

  - `bot`
  - `applications.commands`

- Click on **Copy** to copy the URL from the text field at the bottom.

  Pasting this link would let you invite your bot to the test server you've created.

  :::info
  Discord might ask you to login again, even if you're already logged into Discord. This is just part of Discord's security requirements.
  :::


- Select your test server from dropdown **Add to Server** , when the screen shows up.

  ![](https://i.imgur.com/JFTidxq.png)

- After you fill out the captcha in the final confirmation screen, just check the main channel in your server (usually it's `#general`).

  ![](https://i.imgur.com/f1nFpyp.png)

   It should announce that your bot has been added in your test server.
   
 
 ### Registering Slash Commands
 
 Discord needs you to set up the slash commands, your bot would offer to other users for invocation.
 
To do this, you've to make a POST request to an API endpoint provided by Discord.

You could use `curl` or `httpie` CLI tools. [Discord official documentation](https://discord.com/developers/docs/interactions/slash-commands#registering-a-command) uses Python 3.

We are using a REST client, [Insomnia](https://insomnia.rest/), here (similar to [Postman](https://www.postman.com/product/rest-client/), but way cooler :sunglasses:  ).

- Set up an environment or workspace in Insomnia / Postman
- Add these variables with the corresponding values:
    
   ```json
   {
     "discord_url": "https://discord.com",
     /* Replace with your application ID from Discord*/
     "app_id": "845790496349093958",
     /* Guild ID of the test server */
     "dev_server_id": "123456783456798667"
   }
   ```
   
  You should replace the values of last two fields accordingly.

  Guild ID of your Discord Test Server can easily be obtained from the URL of a channel or message ID in Discord.

- Once you get this, set up two requests under a workspace in Insomnia

  ![](https://i.imgur.com/uGKneTG.png)

  The GET command lists existing guild / server specific slash command registered for the bot.

  The POST command registers it and sends you back the response with success status.

   Both requests are to the same endpoint:

   ```
    {{ discord_url  }}/api/v8/applications/{{ app_id  }}/guilds/{{ dev_server_id  }}/commands
   ```

   To execute, you would need to add authorization header. You've to copy-paste the **Token** of your bot from Discord Developer Portal.
 
  It'd be under **Bot** (left pane navigation), followed by **Token** in the right pane.
   

   ![](https://i.imgur.com/kxJzwQN.png)

- Start by making GET request for the command list endpoint

  It should return empty array (because we have not yet invoked the POST method to register it).

  
  ![](https://i.imgur.com/IXQDSFc.png)
  
- Now, add a payload in the POST request

  ```json
  {
    "name": "wiki",
    "description": "Search India Investments Wiki",
    "options": [
      {
        "type": 3,
        "name": "query",
        "description": "Query to search.",
        "required": true
      }
    ]
  }
  ```

  ![](https://i.imgur.com/v6NA1Qs.png)

  Make sure you review headers, and verify that the payload is of type `application/json`.

  ![](https://i.imgur.com/4yycTr4.png)

- Execute the query. If it goes well, you should see a success message with registered slash command.

  ![](https://i.imgur.com/BpzQf8t.png)

- After this, go back to the GET request and execute it again.

  It should list the slash command registered for the bot

  ![](https://i.imgur.com/zTkxVvM.png)
  
- Head back to Discord, you should see how the slash command shows up :smiley_cat: 

  ![](https://i.imgur.com/8gbLItv.png)


:::info
In Discord, there are two main types of slash commands - guild or server specific command, and global command.

We registered guild specific command as they show up in Discord instantly. But global commands can take up to an hour to show up in Discord, after registering these.

For testing, use guild specific commands. Once you release your bot and other servers might want to use it, move to global slash commands.

For more information, check out Discord developer documentation on Slash Commands.
:::
  
 ### Setting up Deno Deploy
 
 We use [Deno](https://deno.land/) for our codebase, and the hosting platform we use is [Deno Deploy](https://deno.com/deploy).

 To host your bot in the cloud, you have to deploy the application in Deno Deploy, and link the endpoint generated in Discord Developer Portal, so Discord knows 
 - where to forward requests from users in Discord
 - which endpoint to listen to, to get response back to users in Discord

To set up this code in Deno Deploy, follow these steps

- Create an account and sign in to Deno Deploy.

  You should see the [Deno Deploy dashboard](https://dash.deno.com/projects).

- Click on **New Project**

  Enter details of your new project (name, for example), or accept default values.

- You should see an option to deploy from github

  ![](https://i.imgur.com/RbI6K4X.png)

   But before we do that, we need to set up the environment variables correctly.
   
### Setting up Environment Variables in Deno Deploy

These environment variables are needed:

```bash=
GITBOOK_TOKEN
GITBOOK_API_URL
TOKEN
GITBOOK_SPACE_ID
PUBLIC_KEY
```

Out of these five environment variables, you need to use `TOKEN` and `PUBLIC_KEY` from the bot you've set up in Discord Developer Portal, in the previous steps.

- `PUBLIC_KEY` is present in the home screen of your application / bot in Discord Developer Portal.

  ![](https://i.imgur.com/1pUrhuM.png)

  Click **Copy** and get back to Deno Deploy Dashboard

- Cilck **Settings**

  ![](https://i.imgur.com/0KPPapG.png)

  A screen like this should open. Click on **Environment Variables**.

  ![](https://i.imgur.com/lN30dim.png)

- Add the key you've copied from Discord here. The field **Key** should be `PUBLIC_KEY`, and **Value** ought to be the key you've copied.

  ![](https://i.imgur.com/wrJJv5V.png)

- Similarly, copy-paste the **Token** of your bot from Discord Developer Portal.
 
  It'd be under **Bot** (left pane navigation), followed by **Token** in the right pane.

  
  ![](https://i.imgur.com/DxQGUmx.png)

  
  ![](https://i.imgur.com/VXuFfXh.png)

- Next, we've to set up the GitBook related environment variables

  GitBook API is presently in Beta. Please get in touch with their support teams, to obtain link to their API base URL.

  Once you obtain this, add it (without the ending `/` at the end) under `GITBOOK_API_URL`.

  `GITBOOK_TOKEN` is easily obtained from profile settings section, in GitBook, after you login.

  The final piece of puzzle is `GITBOOK_SPACE_ID`. This is the space ID of the GitBook space this application would be searching.

  Unfortunately, due to security reasons, we cannot publicly share that here.  You should reach out to us in [Discord](https://discord.gg/hqBNg4u), and one of our team members can discretely share this ID with you.

  When all environment variables are added, it should look like this:

   
  ![](https://i.imgur.com/ADBFTdq.png)


Once we have these environment variables set up, proceed with deploying the app in Deno Deploy from GitHub.

### Deploying the application from GitHub


 - Click **Continue**, and in the next screen, enter link to entry file from github.

   :::danger
   Note that Deno Deploy needs the file **entrypoint** to your app, not just a link to the github repo.
   :::

   In our case, it's `https://github.com/indiainvestments/slash_commands/blob/main/src/gitbook_commands.ts`

   If you enter this link in the text field, Deno Deploy would display it as follows in the dashboard:


    ![](https://i.imgur.com/YMPv6vs.png)

   You might also want to fork the repo first, in which case the path to the entry point would be slightly different: `<forked repo link>/blob/main/src/gitbook_commands.ts`

   Once it's been successfully linked, you can see it live in Deno Dashboard

![](https://i.imgur.com/rhIpBAM.png)

Exact URLs might be different, but it should behave the same way.

To verify that your application is up, you can hit a health-check endpoint with GET request as follows:

```bash=
$ curl <production live url>/__ping # returns a timestamp
```

The `/__ping` route is a healthcheck route, and can be used to test if your application booted up successfully after latest deployment.

### Forwarding Discord Interactions to Your Live App

We still need Discord to forward slash command interaction payloads to our application.

You can set this up by pasting the link to live production URL in Discord Developer Portal, in the field **INTERACTIONS ENDPOINT URL**


![](https://i.imgur.com/C1xS3Fr.png)


### Result

Now if you run a query, it should return right search results from India Investments wiki

![](https://i.imgur.com/sDaK8Eu.png)
