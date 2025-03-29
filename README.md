# portfolio-api-py (Python API client)

Fake agencies reuse models' pictures. Check where yours are being used.

## Quick start

- [ ] `pip install -e .`
- [ ] Set `HOSTED_SEARCH_URL` and `HOSTED_API_KEY` from the provider's API docs.

```bash
python -c "from portfolio_api_py.client import HostedClient, normalise; print(normalise(HostedClient().search('me.jpg')))"
```

## When the widget does not show up

- Open the browser console and look for blocked requests to faceseek.online.
- Check that your ad blocker or Content-Security-Policy is not removing the script.
- Make sure you replaced `YOURCODE`, and that the code only contains letters, digits, dash and underscore.
- Read the provider's terms and rate limits before you automate anything.

## The embed

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Elsewhere

Related: FaceSeek's API resources page, https://www.faceseek.online/resources#api.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

## License

MIT
