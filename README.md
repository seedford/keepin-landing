# Keepin Landing Page

Static landing page for the Keepin Telegram bot.

- Bot: [@keepint_bot](https://t.me/keepint_bot)
- Channel: [@keepintch](https://t.me/keepintch)
- Repo: keepin-landing

## Files

- `index.html` — the single-page landing (142 lines, 5.7KB, no JS)

## Deploy to Cloudflare Pages

**Quick way (2 minutes):**

1. Push this repo to GitHub:
   ```bash
   cd /root/projects/keepin-landing
   git init && git add -A && git commit -m "Initial landing"
   # create empty repo at github.com/YOUR_USER/keepin-landing
   git remote add origin git@github.com:YOUR_USER/keepin-landing.git
   git push -u origin main
   ```

2. Go to <https://dash.cloudflare.com/> → Pages → Connect to Git → pick `keepin-landing`.

3. Build settings:
   - **Framework preset:** None
   - **Build command:** (leave empty)
   - **Build output directory:** `/` (or leave empty)
   - **Root directory:** `/`

4. Click Save and Deploy. Cloudflare gives you `https://keepin-landing.pages.dev` immediately.

5. Custom domain (optional): In Pages → Custom domains, add `keepin.io` or `keepint.io`. Update DNS in Cloudflare to point CNAME there.

## After deploy

Update the chat menu button in `bot/commands.py`:

```python
await bot.set_chat_menu_button(
    menu_button=MenuButtonWebApp(
        text="🚀 Keepin",
        web_app=WebAppInfo(url="https://keepin-landing.pages.dev"),
    )
)
```

Replace `/opt/linkme/landing/index.html` with a symlink to this repo's file (so future changes deploy automatically):

```bash
ln -sf /root/projects/keepin-landing/index.html /opt/linkme/landing/index.html
```