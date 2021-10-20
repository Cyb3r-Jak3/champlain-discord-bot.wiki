How to Maintain
---

There are three accounts that you will need to run a copy of this project, [GitHub](https://github.com/signup), [Heroku](https://signup.heroku.com/login), [Discord Developer](https://discord.com/developers/docs/intro).


## GitHub
Once you have your GitHub account you will need to fork this project.

## Heroku
Heroku is the platform that the bot runs on. If you add a credit card you get over 1000 hours for free a month which is more than enough.
It is also easy to deploy to and a fork of this repo will automatically. Once you have an account and app created add your deployment token and app names as environment variables.


## Discord Developer
The bot currently needs a permissions' integer of 395405438016
Discord Developer is a key part of this project. Once the repo has been cloned you will need to create a bot and use the credentials that are given. There are a lot of environmental variables that need to be filled out. 

role variables should be in the <@&role_id> format.
Current list:
1. CHANNEL_ID
2. GUILD_ID
3. LOG_LEVEL
4. leader_role
5. mod_role
6. student_role
7. alumni_role
8. professor_role
9. REDIS_TLS_URL or REDIS_URL (Should be filled out automatically on Heroku)
Channels in <#channel_id>
1. homework_channel
2. troubleshooting_channel