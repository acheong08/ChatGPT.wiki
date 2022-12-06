# Development
## Initial setup
`pip3 install revChatGPT --upgrade`
```python
from revChatGPT.revChatGPT import Chatbot

config = {
    "email": "<YOUR_EMAIL>",
    "password": "<YOUR_PASSWORD>"#,
    #"session_token": "<SESSION_TOKEN>", # Deprecated. Use only if you encounter captcha with email/password
    #"proxy": "<HTTP/HTTPS_PROXY>"
}

chatbot = Chatbot(config, conversation_id=None)
chatbot.refresh_session() # You need to log in on the first run
```

## Chatbot functions
```python
    def __init__(self, config, conversation_id=None):
    def reset_chat(self): -> None
    def refresh_headers(self): -> None
    def generate_uuid(self): # Internal use
    def get_chat_stream(self, data): # Internal
    def get_chat_text(self, data): # Internal
    def get_chat_response(self, prompt, output="text")
    def rollback_conversation(self):
    def refresh_session(self):
    def login(self, email, password):
```
##  def get_chat_response(self, prompt, output="text")
Output options: `text`, `stream`
return {'message':message, 'conversation_id':self.conversation_id, 'parent_id':self.parent_id}