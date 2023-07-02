# Methods of authentication

You cannot put multiple forms of authentication into a config at the same time

## Email/Password

- Does not support Google and Microsoft login
- Uses https://github.com/acheong08/OpenAIAuth to authenticate locally

## Access token

- This is what is actually used for authentication and can be found at `https://chat.openai.com/api/auth/session`
- It is valid for 2 weeks
- Recommended method of authentication
- Can be found if you log in to `https://chat.openai.com/` and then go to `https://chat.openai.com/api/auth/session`
