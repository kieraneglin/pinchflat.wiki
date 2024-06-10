## Preamble

You can give Pinchflat a YouTube API key if you need Fast Indexing to be _even faster_ and more accurate.

Most users don't need this, but it can make a huge difference if you're attempting to archive videos that are often quickly deleted or restricted after uploading OR if you want the quickest and most reliable media updates possible.

> [!NOTE]
> By default an API key can perform Fast Indexing for ~65 sources with a polling interval of 10 minutes. If there's an issue with your API access the app will fall back to RSS.

> [!CAUTION]  
> You are at Google's mercy when using the API. If they don't like what you're doing they can restrict/revoke your API access entirely or, potentially, even ban your Google account.
>
> I don't think this is likely to happen, but as a best practice I _strongly_ recommend performing these steps with a burner Google account that's completely separate from your main account.

## Generating the key

1. Visit the [Google Cloud Console](https://console.cloud.google.com)
   - IMPORTANT: make sure you're using the expected Google account. You can select the account you're using in the upper right
2. Create a new project. Note that the text you see in the upper left may be different than mine:

<img src="https://github.com/kieraneglin/pinchflat/assets/569917/5b746fc9-dc2f-4cba-9ba6-9c4a9531c3ed" width="1000">

3. Give your new project any name. Leave the other settings as-is unless you know what you're doing
4. Search for and enable the `YouTube Data API v3`:

<img src="https://github.com/kieraneglin/pinchflat/assets/569917/40d322b0-951b-4362-8060-017c06e79302" width="1000">
<img src="https://github.com/kieraneglin/pinchflat/assets/569917/67e5e7a0-b01a-4901-b02a-447866e629f8" width="500">

5. Generate a new API key:

<img src="https://github.com/kieraneglin/pinchflat/assets/569917/fb44bbec-c562-4d57-b93d-068242944900" width="750">

6. Copy that new key and save it for later
7. Lock down that API key so it can only be used for the `YouTube Data API v3`:

<img src="https://github.com/kieraneglin/pinchflat/assets/569917/e7eb3f2c-2ad8-4219-9550-920fe7cdef13" width="750">
<img src="https://github.com/kieraneglin/pinchflat/assets/569917/9fcfe6c6-b9f4-466b-afa6-7e779e2759ff" width="500">

## Using the key

1. Add the key to Pinchflat and it'll automatically be used for Fast Indexing going forward:

<img src="https://github.com/kieraneglin/pinchflat/assets/569917/782ae6d6-31aa-4bca-816e-8035b2862396" width="750">

## Verifying that it works

1. Wait for the next Fast Indexing run to occur
2. Afterwards, check your logs. If you see `Fetching recent media IDs from YouTube API` and you DON'T see `Failed to fetch YouTube API`, you're in business!
