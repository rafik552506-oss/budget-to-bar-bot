# main.py
import os
import logging
from telegram import Update
from telegram.ext import ApplicationBuilder, CommandHandler, MessageHandler, ContextTypes, filters

# Read token from environment variable
TOKEN = os.environ.get("TOKEN")
if not TOKEN:
    raise RuntimeError("Please set the TOKEN environment variable with your bot token.")

# --- Logging ---
logging.basicConfig(
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
    level=logging.INFO
)

# --- AI Functions (simple examples; you can expand later) ---
def ai_caption(name):
    return f"📸 Professional cocktail shot: {name}\nMinimalistic white background, clean lighting, premium presentation."

def ai_recipe(name):
    return f"🍸 Recipe for {name}:\n- 50 ml spirit\n- 20 ml syrup\n- 15 ml citrus\n- Shake with ice\n- Strain into glass."

def ai_hashtags(name):
    return f"#cocktail #mixology #bartender #recipe #drinks #cocktails #{name.replace(' ', '')}"

def ai_visual(name):
    return f"🎨 Visual concept for {name}: white background, studio lighting, elegant composition."

def ai_idea():
    return "💡 Content Idea: Showcase a budget vs premium cocktail comparison with storytelling."

# --- Commands ---
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "🍸 Welcome to Budget-to-Bar Cocktails!\n\n"
        "Available commands:\n"
        "/caption name\n"
        "/recipe name\n"
        "/hashtags name\n"
        "/visual name\n"
        "/idea"
    )

async def handle_text(update: Update, context: ContextTypes.DEFAULT_TYPE):
    text = (update.message.text or "").strip()
    if not text:
        return

    lowered = text.lower()
    if lowered.startswith("/caption"):
        name = text[len("/caption"):].strip() or "Cocktail"
        await update.message.reply_text(ai_caption(name))

    elif lowered.startswith("/recipe"):
        name = text[len("/recipe"):].strip() or "Cocktail"
        await update.message.reply_text(ai_recipe(name))

    elif lowered.startswith("/hashtags"):
        name = text[len("/hashtags"):].strip() or "Cocktail"
        await update.message.reply_text(ai_hashtags(name))

    elif lowered.startswith("/visual"):
        name = text[len("/visual"):].strip() or "Cocktail"
        await update.message.reply_text(ai_visual(name))

    elif lowered.startswith("/idea"):
        await update.message.reply_text(ai_idea())

    else:
        await update.message.reply_text(
            "Available commands:\n"
            "/caption name\n"
            "/recipe name\n"
            "/hashtags name\n"
            "/visual name\n"
            "/idea"
        )

# --- Main ---
async def main():
    app = ApplicationBuilder().token(TOKEN).build()
    app.add_handler(CommandHandler("start", start))
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle_text))
    app.add_handler(MessageHandler(filters.COMMAND, handle_text))
    # run_polling will keep the bot online (long polling)
    await app.run_polling()

if __name__ == "__main__":
    import asyncio
    asyncio.run(main())
