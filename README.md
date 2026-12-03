# Osonbot.uz

AI platform that creates Telegram bots from plain-language prompts. Live product: https://osonbot.uz

The source code is private (commercial product). This repository describes what the product does and how it is built.

## What it does

Users describe the bot they want in plain language. Osonbot generates the bot, runs it on its own servers, and lets the user keep editing it with follow-up prompts or a visual inline-keyboard constructor.

## Results

1,200+ registered users, 610 bots created, paying customers.

## How it is built

Backend: Java, Spring Boot. Bot runtime: Python, aiogram. AI: Anthropic API, with prompt caching and diff-based editing to keep the cost per bot low. Payments: Click and Payme through webhooks.

## Engineering highlights

Hardened Docker environments for running user-generated bot code on my own servers.

Pricing model designed and integrated end to end.

Telegram mini-app in development.

## Author

Shohruzbek Aliyev, founder of Altron IT Team MChJ. More projects: https://altron.uz
