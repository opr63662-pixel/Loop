# language: Python, file: bot.py, runtime: Python 3.10+
import asyncio
import logging
from aiogram import Bot, Dispatcher, F, Router
from aiogram.filters import CommandStart
from aiogram.types import Message, CallbackQuery, InlineKeyboardMarkup, InlineKeyboardButton

# --- ТВОИ ДАННЫЕ ---
BOT_TOKEN = "9199323967:AAHOfKsHMUU0uwaUBq0S63CAAPgRnKCRnSo"  # Если не сделал /revoke, обязательно сделай и замени на новый
CARD = "2200 5308 3086 3189"  # Твоя карта
# -------------------

logging.basicConfig(level=logging.INFO)
router = Router()

# --- ПРАЙС-ЛИСТ ---
PRICES = {
    "s_50":    {"stars": 50,    "rub": 79},
    "s_100":   {"stars": 100,   "rub": 149},
    "s_150":   {"stars": 150,   "rub": 218},
    "s_250":   {"stars": 250,   "rub": 357},
    "s_350":   {"stars": 350,   "rub": 496},
    "s_500":   {"stars": 500,   "rub": 705},
    "s_750":   {"stars": 750,   "rub": 1052},
    "s_1000":  {"stars": 1000,  "rub": 1400},
    "s_1500":  {"stars": 1500,  "rub": 2095},
    "s_2500":  {"stars": 2500,  "rub": 3484},
    "s_5000":  {"stars": 5000,  "rub": 6959},
    "s_10000": {"stars": 10000, "rub": 13909},
}

def get_price_menu():
    buttons = []
    items = list(PRICES.items())
    for i in range(0, len(items), 2):
        row = []
        for key, val in items[i:i+2]:
            row.append(InlineKeyboardButton(
                text=f"⭐ {val['stars']} — {val['rub']}₽", 
                callback_data=key
            ))
        buttons.append(row)
    return InlineKeyboardMarkup(inline_keyboard=buttons)

@router.message(CommandStart())
async def start(msg: Message):
    await msg.answer(
        "👋 Привет! Здесь ты можешь купить Telegram Stars.\n"
        "Выбери нужный пакет из меню ниже:", 
        reply_markup=get_price_menu()
    )

@router.callback_query(F.data.in_(PRICES.keys()))
async def select_package(call: CallbackQuery):
    key = call.data
    item = PRICES[key]
    
    text = (
        f"💳 <b>Оплата заказа</b>\n\n"
        f"Ты выбрал: <b>{item['stars']} ⭐</b>\n"
        f"Сумма к оплате: <b>{item['rub']} ₽</b>\n\n"
        f"Переведи точную сумму на карту:\n"
        f"<code>{CARD}</code>\n\n"
        f"<i>(Нажми на номер карты, чтобы скопировать)</i>\n\n"
        f"⚠️ В комментарии к переводу ничего не пиши!\n"
        f"После перевода нажми кнопку ниже и отправь чек."
    )
    
    kb = InlineKeyboardMarkup(inline_keyboard=[
        [InlineKeyboardButton(text="✅ Я перевёл", callback_data=f"paid_{key}")]
    ])
    
    await call.message.answer(text, parse_mode="HTML", reply_markup=kb)
    await call.answer()

@router.callback_query(F.data.startswith("paid_"))
async def user_paid(call: CallbackQuery):
    key = call.data.replace("paid_", "")
    item = PRICES[key]
    
    await call.message.answer(
        f"📸 Отправь скриншот чека сюда.\n"
        f"После проверки ты получишь {item['stars']} ⭐."
    )

@router.message(F.photo)
async def get_receipt(message: Message):
    await message.answer("✅ Чек получен! Ожидай зачисления звёзд. Админ проверит оплату.")

async def main():
    bot = Bot(token=BOT_TOKEN)
    dp = Dispatcher()
    dp.include_router(router)
    await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())
    
