We can leverage Github Actions to periodically execute Mastodon Twitter Sync for free. This works with a public Github repository using an environment secret that decrypts your API key settings.

## Security and data protection warnings

1. Please be aware that you need to trust Github/Microsoft that they will not read, decrypt and abuse your Mastodon and Twitter API keys.
2. The Github Actions output will contain debug information about your account activity like the posts that get synchronized or the IDs of posts that you favored.

If you run a high-profile account or are at risk of abuse please do not use Github Actions to synchronize your posts.

## Setup steps

1. Run `mastodon-twitter-sync` locally at least one time so that your `mastodon-twitter-sync.toml` configuration file is populated with your API keys.
2. Create a public Github repository with the name `<USERNAME>/mts-cron`. Example: <https://github.com/klausi/mts-cron>
3. Create a new Github environment with the name "Cron" at `https://github.com/<USERNAME>/mts-cron/settings/environments/new`
![Screenshot of the Github UI for adding a new environment](https://user-images.githubusercontent.com/213229/210547137-7d3138f9-2df1-4214-ab4f-23eb2daca8c9.png)
4. Generate a secure passphrase that will be used to decrypt your settings in the Github Actions environment. Example:
```
pwgen 30
```
5. Add a `GPG_PASSPHRASE` secret to the Cron environment. Paste your generated passphrase from the previous step as value.
![Screenshot of the Github UI for setting the GPG passphrase](https://user-images.githubusercontent.com/213229/210547292-c46effde-7e57-4575-87cd-64f586588c4b.png)
6. Clone your new repository and copy the contents of the `github-cron` folder in the `mastodon-twitter-sync` repository to your checkout. Example:
```
git clone git@github.com:<USERNAME>/mts-cron.git
cd mts-cron
cp -r /path/to/mastodon-twitter-sync/github-cron/. .
```
7. Encrypt your `mastodon-twitter-sync.toml` configuration file with GPG using the generated secure passphrase. Example:
```
gpg -c --cipher-algo AES256 /path/to/mastodon-twitter-sync/mastodon-twitter-sync.toml
cp /path/to/mastodon-twitter-sync/mastodon-twitter-sync.toml.gpg .
```
8. Commit and push the 3 files to your mts-cron repository:
  * `mastodon-twitter-sync.toml.gpg`
  * `cache-cleanup.sh`
  * `.github/workflows/sync.yml`
```
git add .
git commit -m "Initial commit of Github Actions workflow and settings"
git push origin main
```
9. Trigger the execution of `mastodon-twitter-sync` manually in the Github Actions user interface to see if it runs through successfully. Click the "Run workflow" button.
![Screenshot of the Github Actions manual trigger](https://user-images.githubusercontent.com/213229/210549550-d8b1ab7d-b3de-411e-b808-79c58cd78191.png)
