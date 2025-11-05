# ManyCashBot v2.0 — Telegram гра з грошима 💸
# Команди: /cash /balance /pay /steal /buy /shop /top /help
# Автор: ChatGPT x <твій нік> 😎

import logging
import sqlite3
import random
import os
import time
from telegram import Update, User
from telegram.ext import ApplicationBuilder, CommandHandler, ContextTypes

# ===== CONFIG =====
TOKEN = os.environ.get("MANYCASH_TOKEN", "8541051720:AAGi2eB686zNYGU6bs9AMtfHKeDvUNbxW4o")
DB = "manycash.db"
# ==================

logging.basicConfig(format="%(asctime)s - %(name)s - %(levelname)s - %(message)s", level=logging.INFO)


# --- Database ---
def init_db():
    conn = sqlite3.connect(DB)
    cur = conn.cursor()
    cur.execute("""
        CREATE TABLE IF NOT EXISTS balances (
            user_id INTEGER PRIMARY KEY,
            username TEXT,
            balance INTEGER DEFAULT 0
        )
    """)
    cur.execute("""
        CREATE TABLE IF NOT EXISTS cooldowns (
            user_id INTEGER,
            command TEXT,
            last_used INTEGER,
            PRIMARY KEY(user_id, command)
        )
    """)
    cur.execute("""
        CREATE TABLE IF NOT EXISTS inventory (
            user_id INTEGER,
            item TEXT,
            quantity INTEGER DEFAULT 0,
            PRIMARY KEY(user_id, item)
        )
    """)
    conn.commit()
    conn.close()


# --- Balance ---
def get_balance(user_id: int) -> int:
    conn = sqlite3.connect(DB)
    cur = conn.cursor()
    cur.execute("SELECT balance FROM balances WHERE user_id=?", (user_id,))
    row = cur.fetchone()
    conn.close()
    return int(row[0]) if row else 0


def set_balance(user_id: int, username: str, amount: int):
    conn = sqlite3.connect(DB)
    cur = conn.cursor()
    cur.execute(
        "INSERT INTO balances(user_id, username, balance) VALUES(?,?,?) "
        "ON CONFLICT(user_id) DO UPDATE SET balance=excluded.balance, username=excluded.username",
        (user_id, username, amount)
    )
    conn.commit()
    conn.close()


def change_balance(user_id: int, username: str, delta: int):
    bal = get_balance(user_id)
    new = bal + delta
    if new < 0:
        return False, bal
    set_balance(user_id, username, new)
    return True, new


# --- Cooldowns ---
def get_last_used(user_id: int, command: str) -> int:
    conn = sqlite3.connect(DB)
    cur = conn.cursor()
    cur.execute("SELECT last_used FROM cooldowns WHERE user_id=? AND command=?", (user_id, command))
    row = cur.fetchone()
    conn.close()
    return int(row[0]) if row else 0


def set_last_used(user_id: int, command: str, ts: int = None):
    if ts is None:
        ts = int(time.time())
    conn = sqlite3.connect(DB)
    cur = conn.cursor()
    cur.execute("INSERT INTO cooldowns(user_id, command, last_used) VALUES(?,?,?) "
                "ON CONFLICT(user_id, command) DO UPDATE SET last_used=excluded.last_used",
                (user_id, command, ts))
    conn.commit()
    conn.close()


def can_use(user_id: int, command: str, cooldown_seconds: int):
    last = get_last_used(user_id, command)
    now = int(time.time())
    if now - last >= cooldown_seconds:
        return True, 0
    else:
        return False, cooldown_seconds - (now - last)


# --- Helpers ---
def user_to_str(user: User) -> str:
    if user is None:
        return "Unknown"
    if getattr(user, "username", None):
        return f"@{user.username}"
    name = user.first_name or getattr(user, "full_name", None) or str(user.id)
    return name


# --- Commands ---
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "Привіт! Я ManyCashBot 💸\n"
        "Заробляй, кради, купуй і стань найбагатшим!\n\n"
        "Команди:\n"
        "/cash — отримати гроші (10–100 грн, раз на 10 хв)\n"
        "/balance — показати баланс\n"
        "/pay <сума> — передати гроші (відповіддю на повідомлення)\n"
        "/steal — спробувати вкрасти (раз на 3 год)\n"
        "/shop — список товарів\n"
        "/buy <назва> — купити товар\n"
        "/top — топ 10 багатих 💰\n"
        "/help — довідка"
    )


async def help_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    txt = (
        "📘 Довідка:\n"
        "/cash — отримати 10–100 грн (раз на 10 хв)\n"
        "/balance — показати баланс\n"
        "/pay <сума> — передати гроші іншому (у відповіді)\n"
        "/steal — вкрасти у відповіді (1–30 грн, раз на 3 год)\n"
        "/shop — подивитись магазин\n"
        "/buy <назва> — купити товар\n"
        "/top — топ 10 гравців\n"
    )
    await update.message.reply_text(txt)


# /cash
async def cash_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user = update.effective_user
    can, wait = can_use(user.id, "cash", 10 * 60)
    if not can:
        m = int(wait)
        await update.message.reply_text(f"⏳ Зачекай {m // 60}м {m % 60}с перед наступним /cash.")
        return

    amount = random.randint(10, 100)
    ok, new = change_balance(user.id, user.username or user.first_name, amount)
    set_last_used(user.id, "cash")
    await update.message.reply_text(f"{user_to_str(user)} отримав(ла) {amount} грн 💸\nБаланс: {new} грн.")


# /balance
async def balance_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user = update.effective_user
    bal = get_balance(user.id)
    await update.message.reply_text(f"{user_to_str(user)}, у тебе {bal} грн 💰")


# /pay
async def pay_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    msg = update.message
    sender = update.effective_user

    if not msg.reply_to_message:
        await msg.reply_text("Відповідай на повідомлення користувача, якому хочеш передати гроші.")
        return

    target_user = msg.reply_to_message.from_user
    if not context.args:
        await msg.reply_text("Вкажи суму: `/pay 50`")
        return
    try:
        amount = int(context.args[0])
    except:
        await msg.reply_text("Невірна сума.")
        return
    if amount <= 0:
        await msg.reply_text("Сума має бути більше 0.")
        return
    if sender.id == target_user.id:
        await msg.reply_text("Не можна переказати собі 😅")
        return

    sender_bal = get_balance(sender.id)
    if sender_bal < amount:
        await msg.reply_text(f"Недостатньо коштів ({sender_bal} грн).")
        return

    change_balance(sender.id, sender.username or sender.first_name, -amount)
    change_balance(target_user.id, target_user.username or target_user.first_name, amount)
    await msg.reply_text(f"{user_to_str(sender)} передав(ла) {amount} грн {user_to_str(target_user)} 💸")


# /steal
async def steal_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    msg = update.message
    thief = update.effective_user

    can, wait = can_use(thief.id, "steal", 3 * 3600)
    if not can:
        m = int(wait)
        await msg.reply_text(f"⏳ Почекай {m // 3600}г {(m % 3600) // 60}м перед наступним /steal.")
        return

    if not msg.reply_to_message:
        await msg.reply_text("Використай /steal у відповіді на повідомлення жертви.")
        return

    victim = msg.reply_to_message.from_user
    if victim.id == thief.id:
        await msg.reply_text("Не можна вкрасти у себе 😅")
        return

    victim_balance = get_balance(victim.id)
    if victim_balance <= 0:
        set_last_used(thief.id, "steal")
        await msg.reply_text(f"{user_to_str(victim)} і так бідний 😢")
        return

    amount = random.randint(1, min(30, victim_balance))
    change_balance(victim.id, victim.username or victim.first_name, -amount)
    change_balance(thief.id, thief.username or thief.first_name, amount)
    set_last_used(thief.id, "steal")
    await msg.reply_text(f"😈 {user_to_str(thief)} поцупив(ла) {amount} грн у {user_to_str(victim)}!")


# --- Shop ---
SHOP_ITEMS = {
    "бургер": 50,
    "піца": 100,
    "ламборгіні": 10000,
    "кава": 20,
    "будинок": 5000,
    "кіт": 300,
}

async def shop_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    text = "🏪 Магазин:\n"
    for item, price in SHOP_ITEMS.items():
        text += f"- {item.capitalize()} — {price} грн\n"
    text += "\nКупити: /buy <назва>"
    await update.message.reply_text(text)

async def buy_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user = update.effective_user
    if not context.args:
        await update.message.reply_text("Вкажи, що купити. Наприклад: `/buy бургер`")
        return
    item = context.args[0].lower()
    if item not in SHOP_ITEMS:
        await update.message.reply_text("Такого товару немає 😅 Використай /shop для списку.")
        return

    price = SHOP_ITEMS[item]
    bal = get_balance(user.id)
    if bal < price:
        await update.message.reply_text(f"Недостатньо коштів ({bal} грн). Потрібно {price} грн.")
        return

    change_balance(user.id, user.username or user.first_name, -price)
    conn = sqlite3.connect(DB)
    cur = conn.cursor()
    cur.execute("INSERT INTO inventory(user_id, item, quantity) VALUES(?,?,1) "
                "ON CONFLICT(user_id, item) DO UPDATE SET quantity=quantity+1",
                (user.id, item))
    conn.commit()
    conn.close()

    await update.message.reply_text(f"✅ {user_to_str(user)} купив(ла) {item} за {price} грн!")


# /top
async def top_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    conn = sqlite3.connect(DB)
    cur = conn.cursor()
    cur.execute("SELECT username, balance FROM balances ORDER BY balance DESC LIMIT 10")
    rows = cur.fetchall()
    conn.close()

    if not rows:
        await update.message.reply_text("Ніхто ще не має грошей 😅")
        return

    text = "🏆 Топ 10 багатіїв:\n"
    for i, (username, balance) in enumerate(rows, start=1):
        name = username or f"User{i}"
        text += f"{i}. {name}: {balance} грн\n"
    await update.message.reply_text(text)


# --- Main ---
import asyncio  # ✅ додаємо імпорт

def main():
    init_db()
    app = ApplicationBuilder().token(TOKEN).build()

    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("help", help_cmd))
    app.add_handler(CommandHandler("cash", cash_cmd))
    app.add_handler(CommandHandler("balance", balance_cmd))
    app.add_handler(CommandHandler("pay", pay_cmd))
    app.add_handler(CommandHandler("steal", steal_cmd))
    app.add_handler(CommandHandler("shop", shop_cmd))
    app.add_handler(CommandHandler("buy", buy_cmd))
    app.add_handler(CommandHandler("top", top_cmd))

    print("ManyCashBot запущено...")

    # 🔧 Фікс для Python 3.14
    try:
        asyncio.get_running_loop()
    except RuntimeError:
        asyncio.set_event_loop(asyncio.new_event_loop())

    app.run_polling()


if __name__ == "__main__":
    main()
