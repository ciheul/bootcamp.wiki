Level: Intermediate

## Overview
Ada 2 opsi untuk setup bot:
1. Pooling, di mana akan selalu establish connection (sepertinya komunikasi di layer TCP)
2. Webhook (komunikasi di layer HTTP)

Opsi yang direkomendasikan adalah opsi pertama, Pooling. Kelebihannya adalah:
1. Dokumentasi API dan example lengkap sehingga mudah dipahami. 
2. Development dapat dilakukan di localhost karena selalu establish connection di TCP.

## Instalasi
1. Create bot menggunakan `@BotFather`. Search `@BotFather` di app Telegram. Kirim direct message `/newbot` ke `@BotFather`.
2. Install library `python-telegram-bot` menggunakan `$ pip install python-telegram-bot`.
3. Download dan eksekusi salah satu contoh bot di [https://github.com/python-telegram-bot/python-telegram-bot/tree/master/examples](https://github.com/python-telegram-bot/python-telegram-bot/tree/master/examples). Contoh: `$ python conversationbot.py`

## Core
Library `python-telegram-bot` menggunakan `Tornado`, berarti dapat dipastikan merupakan non-blocking server.

Pelajari code `echobot.py` dan `timerbot.py`. Dua bot ini paling mudah dipahami.

## State Machine I

Untuk `conversationbot.py`, ini menggunakan konsep `state machine`. Silakan dibuka kuliah Matematika Diskrit/Algoritma/mata kuliah sejenis.

Konsep dasarnya adalah Graph. Node sebagai state dan Vertex sebagai perpindahan state.

![](https://raw.githubusercontent.com/python-telegram-bot/python-telegram-bot/master/examples/conversationbot.png)

```
def start(): return GENDER
def gender(): return PHOTO
def photo(): return LOCATION
def skip_photo(): return LOCATION
def location(): return BIO
def skip_location(): return BIO
def bio(): return ConversationHandler.END
def cancel(): return ConversationHandler.END

conv_handler = ConversationHandler(
    entry_points=[CommandHandler('start', start)],
    states={
        GENDER: [MessageHandler(Filters.regex('^(Boy|Girl|Other)$'), gender)],
        PHOTO: [MessageHandler(Filters.photo, photo), CommandHandler('skip', skip_photo)],
        LOCATION: [
            MessageHandler(Filters.location, location),
            CommandHandler('skip', skip_location),
        ],
        BIO: [MessageHandler(Filters.text & ~Filters.command, bio)],
    },
    fallbacks=[CommandHandler('cancel', cancel)],
)
```

Seperti terlihat pada gambar dan code, ada 4 node/`states` (GENDER, PHOTO, LOCATION, BIO) yang direpresentasikan dalam kotak berwarna abu-abu. 

`entry_points` di dalam `ConversationHandler` merupakan awal mula state machine dimulai yang direpresentasikan oleh bulatan hitam penuh pada gambar.

Begitu sebaliknya, `fallbacks` merupakan akhir dari state machine yang direpresentasikan oleh bulatan hitam tidak penuh pada gambar. `fallbacks` dapat dipanggil dari state manapun.

Perpindahan antarstate (vertex) terlihat dari `return` setiap function. State machine berakhir ketika `return ConversationHandler.END` dieksekusi. Kebetulan diagram di atas menampilkan state machine yang cukup sederhana. Terlihat dari bentuk state machine yang berurutan.

Gambar pesan berwarna merah merupakan message yang dikirimkan oleh Telegram Bot (`conversationbot.py`).

Gambar pesan berwarna hijau merupakan message yang diinput oleh user.

Perhatikan pada diagram bahwa pesan (message) merah dan hijau sudah diatur berurutan pada gambar. Sebagai contoh:
- Hi, my name is Professor Bot...
- Boy/Girl/Other
- I see! Please send me a photo
- dst...

Perlu untuk diingat ketika perpindahan antarstate, message dari user juga akan dikirimkan ke state berikutnya.

# State Machine II
![](https://raw.githubusercontent.com/python-telegram-bot/python-telegram-bot/master/examples/conversationbot2.png)

State machine untuk `conversationbot2.py`

![](https://raw.githubusercontent.com/python-telegram-bot/python-telegram-bot/master/examples/nestedconversationbot.png)

State machine untuk `nestedconversationbot.py`

Jika sudah memahami konsep dasar State Machine, state diagram ini tidak sulit untuk dipahami.