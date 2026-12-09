# Video field

Use this when users add a video in a form of the application or website. The `<chunkify-video-field>` element uploads the chosen video through an upload link, shows it in the form, and submits its Asset ID with the form's other values. Read [the video field guide](https://chunkify.dev/docs/integration/video-field) and [Customize](https://chunkify.dev/docs/integration/video-field/customize) for the element's attributes, slots, and styling, and the public OpenAPI schema for the upload link fields.

## Create the upload link

- The Project's storage needs a CDN; an upload link cannot be created without one. Check it with the MCP storage tools before creating the link.
- Discover `createUploadLink` and the other upload link tools in the connected Chunkify MCP, and read their current schemas. Reuse an existing link for the same form when one fits.
- List every origin that serves the form in `allowed_origins`, as full origins such as `https://example.com` and `http://localhost:3000`. Each subdomain and port is a separate origin. A link rejects uploads from other websites.
- Set limits close to the traffic the user expects: uploads per hour and per day, an optional total, a maximum file size and duration, and an optional expiry. Anyone who can reach the form can upload within these limits, and uploads use the user's plan.
- Turn on `hold_for_review` when someone must approve videos before they play. Assets from the link then start with `public_playback` off, and the embed does not play them until an approved Asset is updated to `public_playback: true`.
- Changing these settings, pausing, or deleting a link changes a public endpoint: prepare the change and get approval first. Deleting a link keeps its videos.

## Add the field

- Pin the element's release. Load `https://cdn.jsdelivr.net/npm/@chunkify/video-field@VERSION` in HTML, or install `@chunkify/video-field` and import `ChunkifyVideoField` from `@chunkify/video-field/react`. Check the current version with `npm view @chunkify/video-field version`.
- Put the element inside the existing form, with `name` and the link's public URL, `https://chunkify.dev/upload/ULK_ID`, in `upload-link` (`uploadLink` in React). Add `required` when the form needs a video. The upload link's **Builder** tab in the dashboard can also generate this code with the user's styling choices.
- Match the form's design through the element's CSS variables, slots, and `label-*` attributes, as described in Customize. `player="off"` keeps the video's first frame instead of the player, for forms that only collect a video.
- For several videos in one form, add one field per video, each with its own `name`. They can share the link.

## Read the submission

- The form receives the field's `name` with the Asset ID, such as `video=ast_…`; `value-format="embed-url"` submits the embed URL instead. Save it with the rest of the record.
- The browser sends this value, so a visitor can change it. On the server, read the Asset with the official SDK and check that its `upload_link_id` equals the link's ID before saving it. An unknown ID returns an error, and an Asset created any other way has no `upload_link_id`. Store the link's ID in server configuration.
- When a submission replaces a saved video, delete the old Asset through the API if the application no longer needs it. A visitor who removes a video in the field before sending the form already deletes it.
- Videos from forms that are never sent stay in the Project. The link's limits bound them, and the user can find them with the Asset list's `upload_link_id` filter.

## Play the video

- **Embed:** render `https://chunkify.dev/embed/ASSET_ID` as in [Embeds](../SKILL.md#embeds). It needs no further state: the embed shows a processing screen until the video can play. Check `public_playback` and the CDN requirements.
- **The application's own player:** the read on submit saves the playback URL, poster, and timeline-preview URLs that already exist. Add a webhook for `asset.playback_ready` and `asset.ready` that finds the record by Asset ID and fills in the rest, following [the Asset flow](asset-flow.md). Show a processing state until the playback URL is saved, and an error state on `asset.failed`.

## Verify

Upload one real video through the form from an allowed origin. Check that the form receives the Asset ID, that the server check accepts it and rejects an Asset from elsewhere in the Project, and that the video plays through the chosen path. With the application's own player, check that the webhook saves the URLs, including when it arrives before or after the form is saved.
