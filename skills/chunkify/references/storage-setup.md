# Connect storage and a CDN

Use this when the user asks you to connect their storage and CDN to a Chunkify Project or to get a Project ready for production. Until a Project has its own default storage with a CDN, its videos stay in Chunkify temporary storage: files are deleted after 24 hours, embeds don't play, and upload links can't be created. This setup is the user's explicit request to create cloud resources, within the plan they approve.

## Gather what you can

1. Resolve the Project with `list_authorized_projects` and list its storages with the storage tools. An existing customer storage may only need a CDN base URL or to become the default.
2. If the application manages its cloud resources with CDK, Terraform, Pulumi, or similar, extend that code instead of creating resources with one-off commands.
3. Check which provider CLIs are installed with `cf --version` and `aws --version`, then which are signed in with `cf auth whoami` and `aws sts get-caller-identity`. Use only an account the user intends for this Project.
4. With a signed-in CLI, list the account's buckets, and its Cloudflare zones or Route 53 hosted zones, so you can offer them as choices.
5. Find the application's origins in its code and configuration: production, staging, and local development.

## Ask once

Ask everything the request and these findings don't already answer, in one message. Give a suggested answer for each question so the user can confirm them together, and skip questions that are already settled:

1. **Provider**, when nothing decides it: Cloudflare R2 (suggested), Amazon S3, another S3-compatible provider (ask which), or staying on Chunkify temporary storage for now. Say which provider CLIs are already installed and signed in.
2. **Bucket:** reuse one of the listed buckets, naming it, or create a new one with a suggested name based on the Project, such as `acme-videos`.
3. **Playback hostname:**
   - Cloudflare: one of the account's zones, with a suggested subdomain such as `videos.example.com`.
   - AWS: the distribution's `cloudfront.net` address, which works right away, or a custom domain. A custom domain needs a certificate in `us-east-1` and a DNS record; if the zone isn't in Route 53, the user adds that record.
   - Another provider: its CDN or custom-domain option, from its documentation.
4. **Allowed origins:** the origins you found, plus `https://chunkify.dev` for dashboard previews, uploads, and embeds. Ask only for those you couldn't find.
5. **Default storage:** whether the new storage becomes the Project default. A public playback hostname serves every object in its bucket, including source videos uploaded there; say so in this question, and suggest a separate private bucket for sources when the user wants them private.

## Install and sign in

Installing software changes the user's computer, so name the exact command and wait for approval before installing a missing CLI:

- `cf`: `npm install --global cf`. It requires Node.js; Bun isn't supported. To avoid a global install, run it through `npx` instead.
- AWS CLI: the official installer for the operating system, such as `brew install awscli` on macOS with Homebrew. When the right installer isn't clear, link [AWS's installation guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).

The user signs in, for example with `cf auth login`, `aws configure sso`, or `aws sso login`. Then confirm the account with `cf auth whoami` or `aws sts get-caller-identity`. If the user doesn't want to install or sign in, prepare the values and have them connect the storage with the dashboard's storage form instead.

## Present the plan

Then show the exact plan and wait for approval before creating anything:

- the cloud account, bucket, and region or Chunkify processing location;
- the playback hostname, and the DNS record, certificate, or CDN distribution it needs;
- the CORS origins;
- the access key's scope: only this bucket, with object read and write, and who creates it. With Cloudflare, the user always creates it in the dashboard (see [Cloudflare R2](#cloudflare-r2), step 4);
- any step the CLI has no command for, and whether the user does it in the dashboard or you call the provider's API with the CLI's sign-in;
- whether the storage becomes the Project default.

## Cloudflare R2

Follow the [Cloudflare R2 guide](https://chunkify.dev/docs/storage/cloudflare-r2.md) and the [Cloudflare delivery guide](https://chunkify.dev/docs/storage/cloudflare.md) for the settings themselves. Use the `cf` CLI. Its commands return JSON. Find a command with `cf cli search "<task>"`, check its request with `cf schema <command>`, and preview with `--dry-run` before running it. Wrangler also supports R2 buckets, CORS, and custom domains if it is already set up.

1. Create the bucket and note the account ID. The Chunkify endpoint is `https://<ACCOUNT_ID>.r2.cloudflarestorage.com`, the region is always `auto`, and the location is the Chunkify processing location closest to the bucket: `US`, `EU`, or `ASIA`.
2. Connect the custom domain on a zone in the same account, then check the DNS record and certificate. Don't delete existing DNS records; if the name is taken, show the records and let the user choose another name.
3. Merge the bucket's CORS policy with any rules already there, following [the CORS procedure](cors.md). Apply the caching rules from the delivery guide so segments are cached and playlists stay fresh.
4. The user creates the access key in the Cloudflare dashboard. Give them this link, which opens R2's token form with the name and **Object Read & Write** selected and **Apply to specific buckets only** chosen:

   ```
   https://dash.cloudflare.com/<ACCOUNT_ID>/r2/api-tokens/create?type=user&name=Chunkify%20storage&permission=object-write&bucket=<BUCKET>
   ```

   They pick the bucket from the list, click **Create User API Token**, and copy the **Access Key ID** and **Secret Access Key**. Cloudflare doesn't document these link parameters, so also name the three choices in case the form opens empty. Don't try to create it with `cf`: signing in with `cf auth login` never grants permission to create API tokens, and Cloudflare requires the first token that can create others to be made in the dashboard. Hand this step over as described in [Handle access keys](#handle-access-keys).

When `cf` has no command for a step, such as a zone's cache rules in some versions, don't read its stored sign-in token to call Cloudflare's API unless the approved plan says so. Otherwise, give the user the exact dashboard steps: where to go, each rule's name and expression, and its settings. Before changing a zone's rules, read the existing ones and keep them.

## Amazon S3 and CloudFront

Follow the [Amazon S3 guide](https://chunkify.dev/docs/storage/aws-s3.md) and the [CloudFront guide](https://chunkify.dev/docs/storage/cloudfront.md) for the bucket policy, IAM permissions, origin access, caching, and CORS. Use the AWS CLI or the application's infrastructure code.

1. Create the bucket in a Region the Chunkify storage schema lists, and keep Block Public Access on.
2. Create an IAM user for Chunkify with the guide's policy for the bucket and output prefix. Don't reuse a broader existing user.
3. Create a CloudFront distribution with origin access control, apply the guide's caching and response-header settings, and update the bucket policy so only that distribution can read the outputs. An existing distribution can serve the bucket instead.
4. For a custom domain, request the certificate in `us-east-1`, add the domain to the distribution, and create its DNS record in Route 53. When the zone is elsewhere, give the user the exact record to add and check it resolves before continuing.
5. Merge the bucket's CORS policy for browser uploads, following [the CORS procedure](cors.md).
6. Create the IAM user's access key.

## Other S3-compatible providers

Follow the [S3-compatible guide](https://chunkify.dev/docs/storage/s3-compatible.md). Use the provider's own CLI or console for the bucket, CORS, playback hostname, and a key limited to the bucket. Ask for anything the provider's documentation and the signed-in tools don't show: the S3 endpoint URL, the region, and the Chunkify processing location closest to the bucket.

## Handle access keys

Never print secret keys, write them in tracked files, or repeat them in chat or logs.

- A key created by a CLI in your shell: capture the command's JSON output in a file outside the repository with owner-only permissions, and read only the fields you need from it. If the Chunkify CLI already has a token for this Project (check with `npx -y @chunkify/cli@latest config token`, which shows a masked suffix), build the storage request from that file with `jq` and pipe it to the CLI's storage creation command with `--data @-`. Find the command with `chunkify api storages --help`. Otherwise, pass the keys to the `createStorage` tool. Delete the file once Chunkify accepts the storage.
- A key the user creates by hand: tell the user not to paste the keys into the chat, since everything there stays in the conversation history. Then offer one of two ways:
  - If the Chunkify CLI already has a token for this Project, the user saves the keys in a file outside the repository with owner-only permissions, such as `~/.config/chunkify/storage-key.json` with `access_key_id` and `secret_access_key`, and tells you when it's saved. Build the storage request from that file with `jq` and pipe it to the CLI as above, without printing the file. Ask the user to delete it once Chunkify accepts the storage.
  - Otherwise, prepare every other value, and have the user open **Project settings → Storage → New storage** in the Chunkify dashboard, choose the provider, and enter the values and keys there. Continue once the storage is listed.

If the user pastes keys into the chat anyway, use them once for this storage, never repeat them, and recommend rotating the key afterwards: create a new key, update the storage with `updateStorage`, then delete the old key with the provider.

## Connect the storage in Chunkify

1. Create the storage with `createStorage`, using the field names from the live schema. Set `base_prefix` to `chunkify/` unless the user chose another prefix, `cdn_base_url` to the HTTPS playback URL for the bucket root, and `public` to whether the bucket is publicly readable. Chunkify checks the keys by writing, reading, and removing a test object; a failed check creates nothing. Read the error, fix the cause, and try again.
2. Make it the default only if the plan says so, with `updateProject` and its `storage_id`. Updating the Project requires a team owner; otherwise, ask an owner to choose it in **Project settings → Storage**.
3. Use `updateStorage` to add a CDN base URL later or rotate keys. `deleteStorage` removes only the Chunkify connection, never the bucket or its files. It is refused while the storage is the Project default or still used by uploads, sources, or thumbnails.

## Verify and report

Tell the user that a test video incurs processing charges, then create a short Asset in the Project from a video the user names or an existing Source. Wait with `getAsset` until its `status` is `ready`, then take every URL from the Asset; never build paths yourself:

- `cdn_url` is the HLS master playlist on the CDN. Follow the playlist URIs exactly as written: rendition playlists are served by Chunkify's API, which prepares renditions on first request, and their segments come from the CDN.
- `poster.cdn_url` is the poster, and `timeline_previews.cdn_url` is the timeline WebVTT; follow it to one sprite image.

Check these from the application's origin, and from `https://chunkify.dev` when it was added to CORS:

- the master playlist, a rendition playlist, and a segment request with a `Range` header;
- the poster, the timeline WebVTT, and the sprite image;
- a browser upload with its `Content-Type` header, when the application uploads from the browser.

The [CDN delivery guide](https://chunkify.dev/docs/storage/cdn-delivery.md) covers these checks. Report the resources created, by name and ID only, the Chunkify storage ID, whether it is the default, the verification results, and anything left for the user. The Project's **Go live** checklist on the dashboard marks storage and CDN as done once a default storage with a CDN is connected.
