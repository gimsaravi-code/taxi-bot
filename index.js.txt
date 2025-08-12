const venom = require('venom-bot');
const TelegramBot = require('node-telegram-bot-api');

const telegramToken = process.env.TELEGRAM_BOT_TOKEN;
const telegramChatId = process.env.TELEGRAM_CHAT_ID;

if (!telegramToken || !telegramChatId) {
  console.error("Missing TELEGRAM_BOT_TOKEN or TELEGRAM_CHAT_ID");
  process.exit(1);
}

const tgBot = new TelegramBot(telegramToken, { polling: false });

venom.create({
  session: 'taxi-session',
  multidevice: true
}).then(client => {
  console.log("WhatsApp bot started!");
  client.onMessage(message => {
    if (!message.isGroupMsg) {
      const text = `📩 New Taxi Booking:\n\n${message.body}\n\nFrom: ${message.sender.pushname || message.from}`;
      tgBot.sendMessage(telegramChatId, text).catch(console.error);
      client.sendText(message.from, "✅ Thanks! Your booking is received and drivers have been notified.");
    }
  });
}).catch(console.error);
