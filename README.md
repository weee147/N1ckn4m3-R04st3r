# Nick-Roast Generator

Tell it your most epic embarrassing moment and let Gemini hand you the definitive nickname, complete with a savage little verdict.

A single `index.html` page: no dependencies, no build step, just plain HTML, CSS and JavaScript.

**Live site:** [https://weee147.github.io/N1ckn4m3-R04st3r/](https://weee147.github.io/N1ckn4m3-R04st3r/)

## How it works

1. Paste your **Google Gemini API Key** in the field at the top (get a free one at [aistudio.google.com/apikey](https://aistudio.google.com/apikey)).
2. Pick a style: **Gamertag / Twitch**, **Instagram / Aesthetic** or **Toxic / Ruthless**.
3. Write your embarrassing story and hit **Roast me**.
4. Copy the nickname with one click.

## Publish on GitHub Pages

1. Create a repository and upload `index.html` and `README.md` to the root.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and the `/ (root)` folder.
4. After a few minutes your site is live at `https://<your-username>.github.io/<repo-name>/`.

## Privacy and security

- BYOK model: your API key never touches a server of yours. It goes straight from the browser to Google.
- If you tick "Remember the key", it is saved in that browser's `localStorage`. Don't do this on shared devices.
- Stories you write are sent to the Google Gemini API to generate the result. On the free tier, Google may use submitted content to improve its products, so don't write anything you wouldn't want shared.
- Restrict your key (for example to your site's domain in Google Cloud) and never commit it to the repository: anyone with access to your browser could use it.

## Customization

The model is set by the `MODEL` constant at the top of the script. If the model is retired, swap it for a current one from the [Gemini docs](https://ai.google.dev/gemini-api/docs/models).

## License

Released under the [MIT License](LICENSE). Use it, remix it, have fun.
