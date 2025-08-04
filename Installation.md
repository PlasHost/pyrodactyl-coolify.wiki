This will guide you through installation.

## Forethoughts
1. You might want to set up Coolify with Cloudflare. Documented here: [**coolify with Cloudflare**](https://coolify.io/docs/knowledge-base/cloudflare/origin-cert)
2. Basic Coolify knowledge will be helpful in this, but I will try to explain things to the best of my abilities.
3. This wiki page assumes you already have a server set up with Coolify and a project on that server.

## The Installation
Follow these steps to install [**Pyrodactyl**](https://pyrodactyl.dev) with Coolify.

### Step 1: Create a new Resource
1. Head over the the `Projects` tab.
2. Click the Project you want to install your Pyrodactyl server under.
3. Click `+ New` at the top of the page.
4. Search `git`.
5. Click `Public Repository`.
6. Insert this into the `Repository URL (https://)` field: `https://github.com/PlasHost/pyrodactyl-coolify`.
7. Change `Build Pack` to `Docker Compose`.
8. Click `Continue`.

### Step 2: Configure Resource `Environment Variables`
This assumes you did **Step 1**.
1. Click on `Environment Variables` on the left in the `Configuration` tab (you should be in this tab).
2. Configure the Environment Variables to your liking.

### Step 3 (Optional): Enable/Disable Auto Deploy
This assumes you did **Step 1**.
1. Click on `Advanced` on the left in the `Configuration` tab (you should be in this tab).
2. Toggle on or off `Auto Deploy`. (Checked means it will grab my `docker-compose.yaml` file every time I update it.) **NOTE:** *I would recommend disabling this!*

### Step 4 (Optional): Set a Custom URL for Your Pyrodactyl Server
This assumes you did **Step 1**.
1. Click on `General` on the left in the `Configuration` tab (you should be in this tab).
2. Under `Domains`, set the `Domains for Pyrodactyl` to your custom domain.
3. Ensure it has `https://` or `http://` at the front!
4. Click `Save` at the top.

### Step 5: Deploy Your Pyrodactyl Server
This assumes you did **Step 1** and **Step 2**.
1. Click the `Deploy` button on the right of your new resource.
2. Wait for your server to deploy. (You can check this in the `Logs` tab.)

### Step 6: Setup Pyrodactyl
This assumes you have connected successfully to your Pyrodactyl server via an internet browser (new tab).
1. Use the `Terminal` to create a user.
2. Log in with that user.

## Credits
Original help: [**from here**](https://github.com/scanash00/coolify/blob/633244224d33f33f312ed787d5cca2f0bfd0ff19/templates/compose/pyrodactyl.yaml)