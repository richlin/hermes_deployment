# Deply Hermes Agent for basically $0

This is a step-by-step guide to spinning up an Akamai Cloud (Linode) VPS and deploying [Hermes Agent](https://github.com/NousResearch/hermes-agent) on it, wired up to a **free** MiniMax M2.5 model served through OpenRouter, and exposed via a Discord bot you can chat with from your phone.

**What's Linode?** Akamai Cloud's low-cost VPS service (the Linode brand predates Akamai's 2022 acquisition and is still the front-end most developers use). A $5/month Nanode — 1 vCPU, 1 GB RAM, 25 GB SSD — is enough to host a personal AI agent 24/7, and new accounts come with signup credit that covers the first ~2 months.

**What's OpenRouter?** A single API that routes requests to 300+ LLMs (Anthropic, OpenAI, Google, Meta, plus most of the open-source frontier) behind one key and one billing account. A handful of models — including MiniMax M2.5 — are served **free**, rate-limited to ~50 requests/day by default, or ~1,000/day once your account has $10 of lifetime credit on file.

**Total cost:** $0 for the first ~2 months (Akamai signup credit; expires 60 days after account creation) + a one-time **$10** to OpenRouter to unlock the higher free-tier rate limit. After the credit expires, ongoing cost is ~$5/month for the VPS.

---

## Step 0 — Create a local SSH key pair

If you don't already have one on your laptop, generate an ed25519 key pair. You'll paste the **public** key into Akamai in Step 2.

```bash
ssh-keygen -t ed25519
```

Press Enter through the prompts to accept the default path (`~/.ssh/id_ed25519` / `id_ed25519.pub`). A passphrase is optional.

## Step 1 — Create an OpenRouter account + API key

1. Go to [openrouter.ai](https://openrouter.ai) and sign up / log in.
2. Click **API Keys** → **Create**. Give it a name like `hermes-vps` and copy the key (starts with `sk-or-v1-...`). Save it somewhere — you'll paste it into the VPS in Step 4. Set **Expiration** to 1 year. 

*[screenshot: OpenRouter API keys page]*

3. **Optional but recommended:** add **$10 in credits** to your OpenRouter account.
   - Free models on OpenRouter are rate-limited. Without any credit on file, you're capped at roughly **50 free-model requests/day**.
   - Once your account has purchased ≥$10 in credits (lifetime, not balance), that cap jumps to **~1,000 free-model requests/day** — enough for serious daily use of MiniMax M2.5 without ever drawing down the $10.

## Step 2 — Create the Linode (VPS)

*[screenshot: Linode "Create" dropdown]*

1. Go to [cloud.linode.com](https://cloud.linode.com) and log in.
2. Click the **Create** dropdown in the top bar and select **Linode**.
3. **Distribution:** select **Ubuntu 24.04 LTS**.
4. **Region:** pick the closest core compute region. From the US East Coast, **Newark (us-east)** is a good default.
5. **Plan:** scroll to **Shared CPU** and pick **Nanode 1 GB** (~$5/mo, 1 vCPU, 25 GB SSD).

screenshot

6. **Label:** give it a name like `hermes-vps`.
7. **Root Password:** set a strong password (fallback, even if using SSH keys).
8. **SSH Keys:** click **Add an SSH Key** and paste your local **public** key from Step 0 — on macOS/Linux it's at `~/.ssh/id_ed25519.pub` (use `pbcopy < ~/.ssh/id_ed25519.pub` on macOS, or open the file in a text editor). Don't skip this; passwords alone are much weaker.
9. **Network Connection** and **Network Interface Type**: choose default value 
10. **Cloud Firewall:** strongly recommended. Click **Create Firewall**, select **From a Template**. Give it a **Label** (required — e.g. `hermes-fw`). Under **Firewall Template**, select **Public Firewall Template**, and create firewall. 

   *[screenshot: firewall create dialog with Public preset selected + label filled in]*

11. Click **Create Linode**. Provisioning takes ~1 minute.
12. When it shows **RUNNING**, note the **Public IP Address** from the Linode's detail page. 

## Step 3 — Connect to the VPS

From your local terminal (replace with your Linode's IP):

```bash
ssh root@<your-linode-ip>
```

Accept the host fingerprint on first connection.

## Step 4 — Set up Hermes

### 4a. Harden the system and create a non-root user

```bash
# Update packages
apt update && apt upgrade -y

# Set timezone (adjust to your location)
timedatectl set-timezone America/New_York

# Set hostname
hostnamectl set-hostname hermes-vps

# Create non-root user (you'll run Hermes as this user)
adduser admin
usermod -aG sudo admin

# Copy your SSH key to the new user so you can log in as them
rsync --archive --chown=admin:admin ~/.ssh /home/admin

# Exit and reconnect as admin
exit
```

Reconnect as the new user:

```bash
ssh admin@<your-linode-ip>
```

```bash
sudo tee /etc/ssh/sshd_config.d/60-hardening.conf > /dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
EOF
sudo systemctl restart ssh
```

### 4b. Install base dependencies

```bash
sudo apt install -y curl git build-essential python3 python3-venv python3-pip tmux
```

### 4c. Install Hermes Agent

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
source ~/.bashrc
hermes --version
```

### 4d. Configure OpenRouter + MiniMax M2.5 (free)

After the install script finishes, Hermes drops you straight into a setup menu. Select the highlighted default:

```
→ Quick setup — provider, model & messaging (recommended)
```

Walk through the prompts:

1. **Provider:** choose **OpenRouter**.
2. **OpenRouter API key:** paste the key from Step 1. Hermes writes it to `~/.hermes/.env`.
3. **Model:** pick the free MiniMax M2.5 id from the list. If it's not there, scroll to **Enter custom model name** and type it in:
   ```
   minimax/minimax-m2.5:free
   ```

4. **Messaging:** skip for now — you'll configure Discord in Step 5.

If you ever need to rerun this later (e.g. to swap models or rotate keys):

```bash
hermes model
```

**Verify:**

```bash
hermes doctor
hermes chat -q "Say hello in one sentence."
```

### 4e. Keep Hermes alive across SSH disconnects

If you close your terminal, Hermes dies with it. Use `tmux`:

```bash
tmux new -s hermes
hermes --tui
# detach:      Ctrl+b then d
# reattach:    tmux attach -t hermes
```

*[screenshot: Hermes TUI welcome banner]*

## Step 5 — Set up the Discord messaging gateway

Chat with Hermes from any Discord server or DM it directly. You'll create a Discord application, grab its bot token, invite the bot to a server, and wire it into Hermes.

### 5a. Create the Discord application and bot

1. Go to [discord.com/developers/applications](https://discord.com/developers/applications) and click **New Application**. Name it something like `Henry`, agree to the terms, and create it.


2. In the app's left sidebar, open **Bot**. Click **Reset Token** → **Yes, do it!** and **copy the token immediately** — Discord only shows it once.

   *[screenshot: Discord Bot page with "Reset Token" highlighted]*

3. Still on the **Bot** page, scroll to **Privileged Gateway Intents** and enable **Message Content Intent**. Save changes.


4. In the left sidebar, open **OAuth2** → **URL Generator**.
5. Under **Scopes**, tick `bot` and `applications.commands`.
6. Under **Bot Permissions**, tick: **Send Messages**, **Read Message History**, **View Channels**, **Send Messages in Threads**, **Attach Files** and **Embed Links**.


4. Copy the generated URL at the bottom, open it in a browser, pick the server you want the bot in, and authorize. You need **Manage Server** permission on that server.

   *[screenshot: Discord OAuth URL generator with scopes + perms checked]*

### 5c. Wire the bot into Hermes

Back on the VPS, configure the gateway:

```bash
hermes gateway setup
```

Choose **Discord** from the platform list and paste the bot token from Step 5a. You'll then be asked for two more things:

1. **Allowed user IDs or usernames (comma-separated):** paste your own Discord user ID (and anyone else you want to let talk to the bot). Only these users can interact with it.
2. **Home channel ID** (for cron/notification delivery): paste the channel ID where the bot should post scheduled messages. Leave empty to set later with `/set-home`.

> To copy IDs from Discord, first enable **Developer Mode** (User Settings → Advanced → Developer Mode). Then right-click your name / a channel → **Copy User ID** / **Copy Channel ID**.

Now install the gateway as a background service and start it. `install` is a separate step from `setup` — skipping it will make `start` fail with `Unit hermes-gateway.service not found`.

```bash
hermes gateway install
sudo loginctl enable-linger $USER   # keeps the service running after you log out
hermes gateway start
hermes gateway status
```

The service is managed by systemd, so you don't need tmux for it — it will keep running across SSH disconnects and reboots on its own.

**Test it:** in the Discord server, either DM the bot or mention it (`@Henry hello`). You should see a reply within a few seconds.

---

## Cost estimate

- **VPS (Nanode 1 GB):** ~$5/mo. Free for the first **~2 months**. 
- **OpenRouter (MiniMax M2.5 :free):** $0/request. One-time $10 credit purchase to unlock the higher free-tier daily cap (~1,000 requests/day).
- **Effective first-year total:** ~$10 (one-time OpenRouter buy) + ~10 × $5 (VPS after credit expires) ≈ **~$60**, assuming you stay on the free model.

---

That's it — for roughly the price of a few coffees a year, you've got a Hermes Agent running 24/7 on your own VPS, reachable from any Discord client on your phone or laptop, powered by a frontier-grade open model at $0/request.

If you hit a snag on any step, drop a comment below — happy to help debug. And if this saved you an afternoon of trial-and-error, a repost helps the next person find it.

