# Running your own instance

## API Keys and tokens

The bot requires some API keys in order to work properly.
<br/>Make sure not to share any of these keys with anyone, think of them as passwords.

| Service | Where | How | Why |
| ------- | ----- | --- | --- |
| Discord bot token | [Discord Developer Portal](https://discordapp.com/developers/applications/) | If you don't have an application for your bot already, [create one](https://discordjs.guide/preparations/setting-up-a-bot-application.html) in the developer portal. Head to `General Information` in your bot's user page, click `Click to reveal` (under `CLIENT SECRET`) | This is required to login to your bot's user profile. |
| Wolfram Alpha API | [Wolfram\|Alpha APIs](https://products.wolframalpha.com/api/) | Click `Get API Access` under `Get Started for Free` and fill in the required information. | Used with the `query` command. |
| osu! API | [Request API access](https://osu.ppy.sh/p/api) | Refer to the [osu! api wiki](https://github.com/ppy/osu-api/wiki). | Used with commands in the osu! cog.
| Omdb API | [Generate API key](https://www.omdbapi.com/apikey.aspx) | Select `FREE! (1,000 daily limit)` and enter a valid email address (temporary emails are purged.) | Used with the `imdb` command. |
| LastFM API | [Create API account](https://www.last.fm/api/account/create) | Enter the necessary information. Callback URL is not required. | Used with the `lastfm` command. |

### Saving your tokens for use with the bot
Copy the [template-secrets.json](https://github.com/runarsf/rufus/blob/master/src/template-secrets.json) from the main repository and name it `secrets.json`. Put it in the same directory as `template-secrets.json` (`rufus/src/secrets.json`).
Fill in the keys with the appropriate values.
```json
{
	"botToken": "s3cr47-b07-70k3n",
	"wolfram": "w01fr4m-k3y",
	"osu": "p3r-4-m4nc3-p01n75",
	"omdb": "m0v135-4nd-53r135",
	"lastfm": "11573n-2-mu51c"
}
```

## Setting up your environment
Clone the repository
- `git clone -b master https://github.com/runarsf/rufus.git`

### With docker
##### Prerequisites
```
git
docker
docker-compose
```

#### `WARNING` Do not run docker as root!
This can cause docker to change the ownerships of some files to root.
<br/>If you're having troubles with docker or docker-compose, run this to add yourself to the docker group.
<br/>The command will take effect on next login, and will be effective in your current shell session.
```bash
newgrp docker
systemctl start docker
```

#### Starting the bot
```bash
docker-compose up -d
docker-compose logs -f
```
#### Rebuilding
```bash
docker-compose build
```
#### Stopping
```bash
docker-compose down
```

### Without docker
#### Prerequisites
```
git
python>=3.6
pip>=9.0.1
docker
docker-compose
```
- As well as all of the Python packages in [requirements.txt](https://github.com/runarsf/rufus/blob/master/src/requirements.txt).
	- Can be easily installed with `python3 -m pip install -r ./requirements.txt`
- Docker is still needed in use with the runner command.

#### Detaching from the process but still leaving it running
I suggest using tmux, these commands should be able to get you started.
<br/>You can detach from a session using <kbd>CTRL</kbd>+<kbd>b</kbd> <kbd>d</kbd>
```bash
# Create a new session.
tmux new -s rufus
# Attach to existing session
tmux a -t rufus
```