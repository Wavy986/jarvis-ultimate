# JARVIS Ultimate — iPhone build

## Publish with GitHub Pages
1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Choose branch **main** and folder **/(root)**, then Save.
4. Wait for GitHub Pages to publish the HTTPS site URL.
5. Open it in Safari, tap Share → Add to Home Screen.

## Connect the AI gateway
1. Deploy `worker.js` as a Cloudflare Worker.
2. Add Worker secrets: `OPENAI_API_KEY` and `JARVIS_ACCESS_TOKEN`.
3. Optional Worker variable: `OPENAI_MODEL` (default `gpt-6.3-astra`).
4. In JARVIS Settings, enter the Worker URL ending in `/api/chat` and the same private JARVIS token.
5. Test connection. Never put the OpenAI API key in this repository or browser settings.

## iPhone capabilities and limits
This is a web app, not unrestricted iOS control. iOS requires user confirmation and limits app launching and automation. Use Apple Shortcuts for actions such as creating Notes or setting alarms. API usage may cost money separately from a ChatGPT subscription. Local memory/history are stored in Safari website data on this device. The app can send an attached image to your configured AI gateway.
