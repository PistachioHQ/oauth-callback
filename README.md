# oauth-callback

A static page, served by GitHub Pages at
<https://pistachiohq.github.io/oauth-callback/>, that an OAuth provider
redirects to after the founder approves a sign-in. Providers that refuse a
loopback (`http://127.0.0.1`) redirect URL, such as Zoom, use it.

The page reads `code` and `state` from its own address, shows them as one
line with a Copy button, and removes them from the address bar. The founder
pastes that line into the sign-in script running in their terminal
(`deploy/assistant-oauth.py` in `PistachioHQ/agent-platform`). The script
checks the state against the one it sent and exchanges the code for tokens
with the app's client secret, which never leaves the founder's Mac.

`index.html` is the whole site. Its Content-Security-Policy allows only its
own inline script, by hash, and no network requests of any kind. A change to
the script needs a new hash in the policy:

```sh
python3 -c 'import base64,hashlib,re,sys; s=re.search(r"<script>(.*?)</script>", open("index.html").read(), re.S).group(1); print(base64.b64encode(hashlib.sha256(s.encode()).digest()).decode())'
```

GitHub's Pages servers receive the page's full address, code included, as
they do for any request. An authorization code is single use, expires within
minutes, and is useless without the client secret.
