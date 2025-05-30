## Prerequisites

- a GitHub account
- a Cloudflare account (free plan is enough for this usage)
- 15 minutes of time
- [Optional] a domain if you want to use custom domain (via CNAME)

*Cloudflare has been updating the Workers Dashboard UI, so the UI you see may not be exactly the same as the screenshot, but the steps you need to take remain the same.*

## Steps
1. Fork [this repo](https://github.com/lyc8503/onedrive-cf-index-ng) to your own account. *(Maybe btw give it a star before forking? :3)*

   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/e327ac9d-2e0b-4111-be6c-0ea5028d9a6e" alt="fork" width="1024"/>

   You can leave all the options as default, change the repo name if you want.

   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/dc3e2e94-623c-47d5-a52f-04b2cec1d4d5" alt="options" width="1024"/>

2. Edit `config/site.config.js` and modify the options to your need.
   
   Basically if you're Onedrive international user with admin privilege, **All you need to change is `userPrincipalName` and `baseDirectory` for this to work.**
   
   But you may go through `config/site.config.js` to see if you want to customize your page.
   
   If you're using 世纪互联 or not having admin privilege on your organization, please refer to docs for more info.
   
   More docs: https://github.com/lyc8503/onedrive-cf-index-ng/wiki/Configurations

3. Login into your cloudflare, navigate to `Workers & Pages - Overview` and create a new application.

   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/54221ad7-9d9e-4de7-8fdf-56e24db719e1" alt="cloudflare" width="1024"/>

   Choose `Pages` and click on `Connect to Git` button.

   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/efa3419e-3e84-48eb-992a-5b9120e7233e" alt="pages" width="1024"/>
   
   Connect your GitHub account to Cloudflare via OAuth and grant permissions on your forked repo. Choose your forked repo to continue.

   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/31e02e1b-50c9-4bd0-b335-0ace3b09a168" alt="git" width="1024"/>
   
   Choose `Next.js` framework preset and leave other options as default, click on `Save and Deploy`.
   
   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/528644e7-cc8f-4f07-9f41-6c9db2117684" alt="git" width="1024"/>
   
   Wait for the building process to finish, should finish in ~2min. Then click on `Continue to project`.
   
   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/6d5e73ff-9184-420c-89ef-fbabb2e71e21" alt="git" width="1024"/>

   Now visiting the domain provided by Cloudflare (`xxx.pages.dev`) should return something like `Error: Could not access built-in Node.js modules. Please make sure that your Cloudflare Pages project has the 'nodejs_compat' compatibility flag set.`
   
   So let's continue to do that.

4. Change settings and bind KV storage

   Navigate to `Settings - Functions - Compatibility flags`, set `nodejs_compat` for `Production compatibility flags`. (Just type in "nodejs_compat" and save it, this option [might be missing](https://github.com/lyc8503/onedrive-cf-index-ng/issues/50#issuecomment-2830405853) from the dropdown menu.)

   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/3ebf6df9-d674-4188-9d4d-b5b3d6184ac6" alt="func" width="1024"/>

   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/c33c0dd2-6208-414d-9cb5-814214f8511a" alt="compatibility" width="1024"/>
   
   At last, you also need to bind a KV storage.
   
   Navigate to `Workers & Pages - KV`, create a KV storage and choose whatever name you like.

   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/df2a3137-4f8d-4fd9-b81c-69cc665cb21a" alt="kv" width="1024"/>

   Get back to your pages config (`Workers & Pages - Overview - <YOUR_PROJ_NAME> - Settings - Functions`)

   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/87939c95-1387-4623-946a-5956538d9020" alt="func" width="1024"/>

   Bind the created KV storage with `Variable name` set to `ONEDRIVE_CF_INDEX_KV`.

   Unlike the previous step, the **`Variable name`** here **MUST BE** **`ONEDRIVE_CF_INDEX_KV`**, [otherwise it won't work](https://github.com/lyc8503/onedrive-cf-index-ng/issues/40).
   
   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/d0044b06-b837-4edf-9f6a-b7fdad31b394" alt="bind" width="1024"/>

   Now all config is done! Trigger a redeployment manually via Cloudflare dashboard as below or via modifying a random file in your GitHub repo to pick up the new config.
   
   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/e5a46ebe-c271-4ae2-9091-5473f71c3d7e" alt="bind" width="1024"/>

5. Now visit the `<YOUR_PROJ_NAME>-xxx.pages.dev` domain and you will see the guide to setup your account.
   
   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/57c08b68-9b42-4aef-a3d3-dd3042605b39" alt="bind" width="1024"/>

   If you have finished the setup wizard but again get redirected to `Step 1`, it may be caused by cache or Cloudflare KV's latency, please try manually revisiting `https://<YOUR_PROJ_NAME>-xxx.pages.dev` 1~2 minutes later.
