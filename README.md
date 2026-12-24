# Remix My Face is retired

Use [Leap Avatars](https://github.com/leap-ai/leap-ai-avatars) to turn one selfie into a profile picture or headshot. Try its local demo without a key.

The original example calls the former Remix API. Do not use the old demo or enter an API key in a browser. The source and previous instructions remain in the commit history.

## Can I run this entirely offline?

The Avatars demo works offline after you download it. It shows a fixed illustration. To make an avatar from a photo, you need an internet connection. You can preview the photo locally. When you give permission and select **Check price**, the app uploads it to Leap. Generating an image uses paid credit.

## Build with the current API

1. Keep the API key on your server.
2. Get permission to use the photo. [Upload it to Leap](https://www.tryleap.ai/docs/files).
3. Use the file ID as the [avatar reference](https://api.tryleap.ai/v1/public/models/leap/avatar@1).
4. [Check the price](https://www.tryleap.ai/docs/pricing) before you start a generation.

The original project uses the [MIT license](https://choosealicense.com/licenses/mit/).
