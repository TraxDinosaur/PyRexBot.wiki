# PyBotRex 🦖
A simple yet powerful Python library to create advanced Telegram bots effortlessly. Built on top of `python-telegram-bot`, PyBotRex provides intuitive methods to handle commands, messages, buttons, and more!

<p align="center">
  <img src="https://i.ibb.co/vVx1xfb/Picsart-25-01-20-22-05-41-616.png" alt="PyBotRex Logo" width="300"/>
</p>

## Features 🚀
- **Simple Command Handling**: Quickly add commands like `/start` or `/help`.
- **Advanced Messaging**: Send text, photos, videos, and files with inline buttons.
- **Inline Buttons Made Easy**: Create interactive buttons with one method.
- **Error Handling**: Centralized error management for your bot.
- **Flexible Deployment**: Supports both polling and webhook modes.

---

## Installation 🛠️

Install PyBotRex using pip (coming soon):
```bash
pip install pybotrex
```

For now, clone the repository:
```bash
git clone https://github.com/your-repo/pybotrex.git
cd pybotrex
```

---

## Quick Start 🏁

Here’s how to build a basic Telegram bot with **PyBotRex**.

### 1. Initialize the Bot
Create a new bot using BotFather and get the API token. Then, initialize PyBotRex:

```python
from pybotrex import PyBotRex

# Replace 'YOUR_BOT_TOKEN' with your Telegram bot token
bot = PyBotRex(token="YOUR_BOT_TOKEN")
```

### 2. Add a Command
Add a `/start` command to greet users:

```python
async def start_command(update, context):
    await bot.reply(update, "Welcome to PyBotRex! 🦖")

bot.add_command("start", start_command)
```

### 3. Run the Bot
Start the bot using polling or webhook:

```python
# For polling
bot.start()

# For webhook (if you have a server and URL)
bot.start(webhook_url="https://your-webhook-url.com", port=8443)
```

---

## Full API Reference 📚

### **Initialization**
```python
PyBotRex(token: str)
```
- **`token`**: Telegram bot token obtained from BotFather.

---

### **Core Methods**

#### **`start(webhook_url=None, port=8443)`**
Start the bot with polling or webhook.
- **`webhook_url`** *(optional)*: URL for webhook mode. Defaults to polling if `None`.
- **`port`** *(optional)*: Webhook port (default is `8443`).

---

#### **`add_command(name: str, callback)`**
Add a command handler.
- **`name`**: Command name (e.g., `"start"` for `/start`).
- **`callback`**: Async function to handle the command.

---

#### **`handle_message(callback, text_only=True)`**
Handle incoming messages.
- **`callback`**: Async function to process messages.
- **`text_only`** *(optional)*: Whether to process only text messages (default `True`).

---

#### **`handle_button_click(callback)`**
Handle inline button clicks.
- **`callback`**: Async function to process button clicks.

---

#### **`handle_inline_query(callback)`**
Handle inline queries.
- **`callback`**: Async function to process queries.

---

#### **`set_commands(commands: dict)`**
Set bot commands for the Telegram menu.
- **`commands`**: A dictionary of `{command: description}` pairs.

Example:
```python
await bot.set_commands({
    "start": "Start the bot",
    "help": "Get help using the bot"
})
```

---

#### **Messaging Methods**

##### **`send_text(chat_id: int, text: str, buttons=None)`**
Send a text message.
- **`chat_id`**: ID of the recipient chat.
- **`text`**: Message text.
- **`buttons`** *(optional)*: Inline buttons.

Example:
```python
buttons = bot.create_buttons([("Click Me", "button_click")])
await bot.send_text(chat_id=123456789, text="Hello!", buttons=buttons)
```

##### **`send_photo(chat_id: int, photo, caption=None, buttons=None)`**
Send a photo with an optional caption and buttons.

##### **`send_file(chat_id: int, file, caption=None, buttons=None)`**
Send a file.

##### **`send_video(chat_id: int, video, caption=None, buttons=None)`**
Send a video.

##### **`reply(update: Update, text: str, buttons=None)`**
Reply to a user message.

---

#### **Message Management**

##### **`edit_message(chat_id: int, message_id: int, new_text: str, buttons=None)`**
Edit an existing message.

##### **`delete_message(chat_id: int, message_id: int)`**
Delete a message.

---

#### **Utility Methods**

##### **`create_buttons(button_data: list[tuple[str, str]])`**
Create inline buttons.
- **`button_data`**: List of tuples `(button_text, callback_data)`.

Example:
```python
buttons = bot.create_buttons([("Option 1", "opt1"), ("Option 2", "opt2")])
```

##### **`get_user(user_id: int)`**
Get user or chat details.

##### **`get_bot_info()`**
Get bot details.

---

#### **Error Handling**

##### **`handle_errors(callback)`**
Add a global error handler.

Example:
```python
async def error_handler(update, context):
    print(f"Error occurred: {context.error}")

bot.handle_errors(error_handler)
```

---

### Advanced Usage 💡

#### Inline Query
```python
async def inline_query_handler(update, context):
    results = [
        InlineQueryResultArticle(
            id="1", title="Option 1", input_message_content=InputTextMessageContent("You selected Option 1")
        ),
        InlineQueryResultArticle(
            id="2", title="Option 2", input_message_content=InputTextMessageContent("You selected Option 2")
        )
    ]
    await update.inline_query.answer(results)

bot.handle_inline_query(inline_query_handler)
```

---

## Examples 📖

### Echo Bot
```python
async def echo(update, context):
    await bot.reply(update, update.message.text)

bot.handle_message(echo)
bot.start()
```

### Button Interaction
```python
async def start(update, context):
    buttons = bot.create_buttons([("Yes", "yes_callback"), ("No", "no_callback")])
    await bot.reply(update, "Do you like PyBotRex?", buttons)

async def button_handler(update, context):
    query = update.callback_query
    await query.answer()
    await query.edit_message_text(f"You selected: {query.data}")

bot.add_command("start", start)
bot.handle_button_click(button_handler)
bot.start()
```

---

## Contributing 🤝
Feel free to contribute by reporting issues or submitting pull requests on [GitHub](https://github.com/TraxDinosaur/PyRexBot).

---

## License 📄
PyBotRex is licensed under the [CC-BY-SA 4.0 License](https://github.com/TraxDinosaur/PyRexBot/blob/main/LICENSE).

---

## Support ❤️
Have questions or need help? Reach out via our [Support](https://traxdinosuar.github.io).
