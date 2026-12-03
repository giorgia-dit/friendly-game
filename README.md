# Wonka: the sweetest Christmas game

A Christmas game for my friends (December 2024), inspired by the golden ticket from *Charlie and the Chocolate Factory*.

I mailed each friend a chocolate bar, but only one lucky bar hid a golden ticket inside. The website is where the game was followed by everyone.

## How it works

- **Track the deliveries**: each friend can follow the status of their chocolate bar shipment.
- **Mark it as received**: once the chocolate arrives, friends confirm it on the website.
- **Find the golden ticket**: the website reveals when the golden ticket has been found, and by whom.

## Tech stack

- Python, Django
- HTML, CSS (Bootstrap)
- Adobe Illustrator (graphics)
- Deployed on Render (now offline)

## Run locally

```bash
git clone https://github.com/giorgia-dit/friendly-game.git
cd friendly-game
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```
