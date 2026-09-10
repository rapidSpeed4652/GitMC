# GitMC

Host Minecraft servers (Java & Bedrock) directly from GitHub Actions — no VPS, no port forwarding, no cost.

**Repo:** https://github.com/rapidSpeed4652/GitMC

---

## Table of contents

- [Java Server](#java-server)
- [Bedrock Server](#bedrock-server)
- [Customisation](#customisation)
- [Backup](#backup)
- [Limitations](#limitations)
- [Discretion](#discretion)

---

## Java Server

### Steps to set it up

1. **Make a new GitHub account** — yes, even if you already have one. (See [Discretion](#discretion).)
2. **Fork this repo** and make sure the fork is set to **private**.
3. Open the **Actions** tab and select the **Java Server** workflow.
4. Click **Run workflow**.
5. Click on the **server** job and wait for the server to start.
6. Once the server is running you'll see it in the logs — **copy the IP from the logs**, and don't forget to include the port.
7. Paste the server IP into Minecraft and play!

---

## Bedrock Server

### Steps to set it up

1. **Create a new GitHub account** — yes, even if you already have one. (See [Discretion](#discretion).)
2. **Fork the repo** (make sure the forked repo is **private**) and open the **Actions** tab.
3. Run the **Bedrock Server** workflow.
4. **Check the logs for the IP.** When the IP appears, remove the `udp://` part and copy it. Enter the IP and the port **separately** in their respective boxes in Minecraft.
5. Join and enjoy!

---

## Customisation

1. Run the server **at least once**, then download `server.zip` from the repo's **Releases**.
2. Extract the `.zip` and make your changes — add mods, add plugins, edit `server.properties`, and so on.
3. Zip the folder back up and upload it as a **GitHub release**.

> **Important:** use the **same tag** as the release before it, otherwise the workflow won't pick up your changes.

---

## Backup

There is **no automatic backup** yet. In case your forked repo is suddenly taken down — or just for the safety of your world — download `server.zip` and upload it to a cloud storage provider of your choice (Google Drive, Dropbox, etc.).

An automatic method is in the works.

---

## Limitations

| Edition | Max runtime per session | Notes |
| --- | --- | --- |
| **Java** | 6 hours | Hard limit for a single run. |
| **Bedrock** | 1 hour | Must be restarted afterwards by cancelling the workflow and starting it again. |

---

## Discretion

Running servers on GitHub Actions is **bannable**, which is why we recommend creating a new account for running them.

While we provide the resources to host the servers, we **do not encourage abusing the service**.

We are not affiliated with either Mojang or Microsoft.
