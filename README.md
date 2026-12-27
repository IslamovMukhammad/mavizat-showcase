<p align="center"><img src="images/hero.jpg" alt="Three Mavizat screens: quiet mode, the counter and shared statistics" width="100%"></p>

# Mavizat

A quiet counter for dhikr (short phrases of remembrance, repeated and counted) that lives inside Telegram. Nothing to install: open the bot, tap, and it counts.

**[Open in Telegram](https://t.me/mavizat_bot)** · [Channel](https://t.me/mavizat) · Uzbek (Latin and Cyrillic) and Russian

> This is a showcase. The app is live, so the source code is private.

## In numbers

| So far | Number |
|---|---|
| People who joined in the first two days | **498** |
| People in total | **550+** |
| Active people on the busiest day | **274** |
| Taps counted | **230,000+** |

<sub>25–27 December 2026, before the official start on 1 January. Numbers are updated by hand.</sub>

## What it does

| Count | Together | Quiet mode |
|:---:|:---:|:---:|
| <img src="images/count.jpg" width="240" alt="Counter with a 33-petal pattern"> | <img src="images/together.jpg" width="240" alt="Weekly total and a list with most names hidden"> | <img src="images/quiet.jpg" width="240" alt="Dark screen with only the number"> |
| 33 petals light up, one for each tap | Shared daily goals and one common total | Only the number, nothing else |

<sub>Screens show sample data.</sub>

- **Works without internet.** Taps stay on the phone and are sent when the connection returns.
- **Private by default.** Your name is hidden in the ranking until you turn it on.
- **Gentle reminders.** Morning and evening, and one button makes them silent.

## The hard parts

- **No tap may be lost.** People tap for half an hour on weak mobile internet. Every tap is saved on the phone first, sent in small batches, and a repeated batch is never counted twice.
- **Fair counting.** When the same account is open on two phones, only one of them counts at a time, and nothing disappears when a person switches phones.

## Built with

| Part | Tools |
|---|---|
| App | TypeScript, Preact, Vite, Telegram Mini Apps |
| Server | Postgres and edge functions on Supabase |
| Hosting | Cloudflare |
| Quality | 690+ automated tests |

Designed and built by one person, with Claude Code as a coding assistant.

## About me

**Muhammad Islamov**, Samarkand, Uzbekistan. I make small, calm apps for Telegram and macOS.
[GitHub](https://github.com/IslamovMukhammad) · [LinkedIn](https://www.linkedin.com/in/muhammad-islamov-45783b22b/)

<sub>© 2026 Muhammad Islamov. Text and images may not be reused without permission.</sub>
