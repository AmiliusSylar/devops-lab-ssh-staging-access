<p align="center"><img src="assets/banner.svg" alt="SSH: Get Into the Staging Server (and Lock the Door)" width="100%"></p>

| | |
|-|-|
| **Time** | 90 min |
| **Cost** | free |
| **You need** | Your Ubuntu environment (WSL or OrbStack machine) with sudo |

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=a0bb4376" width="300" alt="A key travels from the laptop to the server and is refused because of bad modes on the ssh folder, then accepted after chmod 700"></p>

Your mentor opens a terminal next to yours and slides over a sticky note: *"staging, user deploy, password clippy-deploy."*

*"This is how we all started,"* the mentor says. *"A password on a note, for a server that has a release on it. Today you do what every engineer does on day one: get proper access with a **key**, then close the door behind you so nobody else can use a password. I will sit here and ask questions, but you type."*

The session has two acts. In **Act 1** you get in properly: log in once with the password, replace it with an SSH key, and find out why your key is refused (it will be). In **Act 2** you lock the door without locking yourself out, ship the release file, and look at a private dashboard that is deliberately not exposed to the internet.

> [!IMPORTANT]
> **Your mission**
> - Log in with the password once, then replace it with an **SSH key**
> - Diagnose why your key is refused (it will be refused)
> - **Harden** the SSH daemon without locking yourself out
> - **Transfer** a release and prove it arrived intact
> - Reach a private service through an **SSH tunnel**

**Time:** 90 min | **Cost:** free | **You need:** your Ubuntu environment (WSL or OrbStack machine) with `sudo`. The "server" is a second SSH daemon on port 2222 of your own machine, `sudo ./teardown.sh` removes it.

> [!NOTE]
> **New to SSH?** Every step below gives you the command, what you should see and what it means. The one thing to keep in mind all along: **look at your prompt**. It tells you on which machine your next command will run.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Before you start: two machines, two keys

**SSH** opens a terminal on another computer, encrypted. In this lab the "other computer" is a second SSH server on your own machine, on port **2222**, with a user called `deploy`. It behaves exactly like a remote server.

**Where am I?** Your prompt changes when you are logged in to the server:

```text
you@laptop:~/devops-lab-ssh-staging-access$      <- your machine
deploy@lab-machine:~$                             <- the server (you typed ssh ...)
```

Type `exit` (or press `Ctrl+D`) to leave the server and come back to your machine.

**Keys instead of passwords.** `ssh-keygen` makes a **key pair**, two files:

| File | Name | Share it? |
|------|------|-----------|
| private key | `~/.ssh/id_ed25519` | **never**. It proves you are you. Mode `600` (only you can read it) |
| public key | `~/.ssh/id_ed25519.pub` | yes. You put it on every server you want to enter |

The server keeps the public keys it trusts in `~/.ssh/authorized_keys` of the user (here `/home/deploy/.ssh/authorized_keys`). When you connect, your machine proves it holds the matching private key. No password travels.

**Editing files.** You will edit text files with `nano FILE` (add `sudo` in front for files owned by root): move with the arrows, type, then `Ctrl+O`, `Enter` to save and `Ctrl+X` to quit.

**Two terminals.** Open a second tab now (Windows Terminal `Ctrl+Shift+T`, Mac Terminal `Cmd+T`, then enter your Ubuntu environment as usual). Terminal 1 is where you work. Terminal 2 shows the server's log.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Act 1: set the scene

In terminal 1, go into the lab folder and start the staging server:

```bash
cd devops-lab-ssh-staging-access
sudo ./setup.sh
```

It installs the SSH server if needed and ends with:

```text
Staging server is up on 127.0.0.1 port 2222. User: deploy   Password: clippy-deploy
Server log: sudo tail -f /var/log/clippy-sshd.log
```

In terminal 2, follow the server log (`tail -f` keeps printing new lines; `Ctrl+C` stops it). Keep it open for the whole lab:

```bash
sudo tail -f /var/log/clippy-sshd.log
```

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - Recon: the old way

<p align="center"><img src="assets/gifs/recon.gif?v=d2a4b117" width="640" alt="Terminal recording: the server accepts passwords and root login, and the ssh folder is world-writable"></p>

**Step 1. Log in with the password.**

```bash
ssh -p 2222 deploy@127.0.0.1
```

`-p 2222` is the port, `deploy@127.0.0.1` is "user deploy on that address". The first time, SSH asks:

```text
The authenticity of host '[127.0.0.1]:2222 ([127.0.0.1]:2222)' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Type `yes`, then the password `clippy-deploy` (nothing appears while you type it). Your prompt becomes `deploy@...`: you are on the server. Look at terminal 2: the server wrote a line about your login. What did you just do when you typed `yes`? (Look up "SSH host key fingerprint".)

**Step 2. While you are on the server**, look at the `.ssh` folder of `deploy`:

```bash
ls -ld ~/.ssh
```

It shows `drwxrwxrwx ... deploy deploy ... /home/deploy/.ssh`: everybody may write in it. Remember that. Do not change it yet. Type `exit` to come back to your machine.

**Step 3. Read the server's settings** (from your machine). `sshd -T` prints the settings the server really uses; `grep` keeps only the interesting ones:

```bash
sudo sshd -T -f /etc/clippy-lab/sshd_config | grep -Ei 'passwordauth|permitroot|allowusers|x11|kbdinteractive'
```

You should see:

```text
permitrootlogin yes
passwordauthentication yes
kbdinteractiveauthentication yes
x11forwarding yes
```

Which of these would an auditor flag, and why?

> [!NOTE]
> **Think** Why is a password on a sticky note worse than a password in a password manager, and a password in a password manager worse than a key?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - Build: keys instead of passwords

**Step 1. Make your key pair** (on your machine):

```bash
ssh-keygen -t ed25519 -C "you@clippy"
```

Press `Enter` to accept the file name. Then type a **passphrase** twice (it protects the private key if somebody copies it; nothing appears while you type). Look at what it made:

```bash
ls -l ~/.ssh
```

```text
-rw------- 1 you you 399 ... id_ed25519
-rw-r--r-- 1 you you  92 ... id_ed25519.pub
```

Which one is safe to share? What mode does the private key have?

**Step 2. Put the public key on the server.** `ssh-copy-id` does it for you, using the password this one last time:

```bash
ssh-copy-id -p 2222 deploy@127.0.0.1
```

It ends with `Number of key(s) added: 1` and `Now try logging into the machine`.

> [!NOTE]
> **Predict** The key is now on the server. Will `ssh -p 2222 deploy@127.0.0.1` log you in without asking for the password? Write your answer first.

**Step 3. Try it.**

```bash
ssh -p 2222 deploy@127.0.0.1
```

It asks for the password again (press `Ctrl+C`). This is the best part of the lab. Investigate from **both sides**:

- **Client side:** `-vv` makes SSH tell you everything it tries. Run it and look for the lines that mention your key:

```bash
ssh -vv -p 2222 deploy@127.0.0.1
```

```text
debug1: Next authentication method: publickey
debug1: Offering public key: /home/you/.ssh/id_ed25519 ED25519 SHA256:...
debug1: Authentications that can continue: publickey,password,keyboard-interactive
```

Your machine offered the key, and the server simply moved on to the next method. Press `Ctrl+C`.

- **Server side:** the server says why in its log, in terminal 2. Find this line:

```text
Authentication refused: bad ownership or modes for directory /home/deploy/.ssh
```

> [!WARNING]
> **Break it** Fix it the way a professional would: the server's `~/.ssh` directory must be `700` and `authorized_keys` `600`, owned by `deploy`. Why does sshd *refuse* a key when the directory is writable by others? Who could abuse that?

Log in with the password one more time, fix the two modes on the server, check, and leave:

```bash
ssh -p 2222 deploy@127.0.0.1
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
ls -ld ~/.ssh ~/.ssh/authorized_keys
exit
```

Now `ssh -p 2222 deploy@127.0.0.1` lets you in with your key (it asks for your **passphrase**, not the server password). Passwordless login means you are done with this part.

### A friendly name

Typing `-p 2222 deploy@127.0.0.1` every time is tiring. Create your SSH client config with `nano ~/.ssh/config` and type this block:

```text
Host clippy-staging
    HostName 127.0.0.1
    Port 2222
    User deploy
    IdentityFile ~/.ssh/id_ed25519
```

Save, quit, and give the file the mode SSH expects, then save a copy of the block in this repo as `ssh_config_snippet` (the checker reads it):

```bash
chmod 600 ~/.ssh/config
cp ~/.ssh/config ssh_config_snippet
ssh clippy-staging
```

The last line logs you in. `exit` again. **Never copy your private key into this repo.** `verify.sh` checks.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - Act 2: lock the door

Now that the key works, turn passwords off. Open the server's configuration:

```bash
sudo nano /etc/clippy-lab/sshd_config
```

Change these lines (change `yes` to `no` where they exist, and add the lines that are missing at the end):

```text
PasswordAuthentication no
PermitRootLogin no
X11Forwarding no
AllowUsers deploy
```

**The safe order is what this part trains.** A broken SSH config can lock you out of a real server for good, so:

1. **Keep a session open.** In a new terminal tab, run `ssh clippy-staging` and leave it logged in: it is your lifeline.
2. **Test the new config before applying it.** No output means it is valid:

```bash
sudo sshd -t -f /etc/clippy-lab/sshd_config
```

3. **Reload without dropping sessions** (`HUP` asks the server to re-read its config; the PID comes from a file):

```bash
sudo kill -HUP $(cat /run/clippy-sshd.pid)
```

4. **Open a second session** (`ssh clippy-staging`) and confirm you can still log in before you close the first one.

> [!NOTE]
> **Predict** A bot tries the right password: `ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no -p 2222 deploy@127.0.0.1`. Will it get in? Try it and read the error.

You should see:

```text
deploy@127.0.0.1: Permission denied (publickey,keyboard-interactive).
```

The brackets list the login methods the server still accepts. One more is still on: `keyboard-interactive`. With PAM enabled it can bring passwords back through the side door. Add the line `KbdInteractiveAuthentication no` to the config, then test it (step 2) and reload (step 3). Try the bot command again until the error says only:

```text
deploy@127.0.0.1: Permission denied (publickey).
```

> [!NOTE]
> **Think** You skipped step 2 and the config had a typo. What happens to the daemon, and why is the first open session your lifeline? On a cloud server with no console access, how could this still end in a rebuilt machine?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - Ship the release

The release file is `release/clippy-1.4.0.tar.gz` in this repo (`setup.sh` made it).

**Step 1. Copy it to the server** with `scp` ("secure copy"). The destination `clippy-staging:uploads/` means "the folder `uploads` in deploy's home on the server called clippy-staging":

```bash
scp release/clippy-1.4.0.tar.gz clippy-staging:uploads/
```

**Step 2. Prove it arrived intact.** A SHA-256 checksum is a fingerprint of a file: one changed byte gives a completely different one. Compute it on your side, then on the server (`ssh clippy-staging 'command'` runs one command there and comes back):

```bash
sha256sum release/clippy-1.4.0.tar.gz
ssh clippy-staging 'sha256sum uploads/clippy-1.4.0.tar.gz'
```

The two long codes must be identical. Save both lines for your submission.

**Step 3. Do it again with `rsync`**, twice:

```bash
rsync -avz --progress release/clippy-1.4.0.tar.gz clippy-staging:uploads/
rsync -avz --progress release/clippy-1.4.0.tar.gz clippy-staging:uploads/
```

Compare the `sent ... bytes` line of the two runs. What does the second run do differently, and why does that matter for a 2 GB file?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 5 - The private dashboard (tunnels)

The server runs an internal dashboard on `127.0.0.2:9000`, meant only for people on the private network. Pretend you cannot reach that address from your laptop (do not curl it directly).

An SSH **tunnel** carries traffic through your SSH connection: here, "port 8000 on my machine leads to `127.0.0.2:9000` as seen from the server". `-f` sends SSH to the background, `-N` means "no remote command, just the tunnel", `-L` is the port mapping:

```bash
ssh -f -N -L 8000:127.0.0.2:9000 clippy-staging
curl http://localhost:8000
```

You should see `Clippy internal dashboard. Secret token: dash-...` (your token differs).

1. Save the response into `tunnel.txt` in this repo: `curl -s http://localhost:8000 > tunnel.txt`.
2. Find the tunnel on your machine: `ss -ltnp | grep 8000`. Which process owns the port?
3. Close it: `pkill -f 'ssh -f -N -L 8000'`. Does `curl localhost:8000` still work?

> [!NOTE]
> **Think** Compare opening port 9000 on the firewall with using this tunnel. What can an attacker do in each case? What would you use if the whole team needed access every day?

> [!TIP]
> **Stuck?**
>
> | You see | It means | Do this |
> |---------|----------|---------|
> | `Connection refused` on port 2222 | the lab server is not running | `sudo ./setup.sh` (it starts over: redo the key steps) |
> | `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` | you ran `setup.sh` again and the server is "new" | `ssh-keygen -R "[127.0.0.1]:2222"`, then connect again |
> | `Bad owner or permissions on /home/you/.ssh/config` | your config file is readable by others | `chmod 600 ~/.ssh/config` |
> | you locked yourself out after Part 3 | the config has a mistake and no session is open | `sudo nano /etc/clippy-lab/sshd_config`, fix it, `sudo sshd -t -f /etc/clippy-lab/sshd_config`, then reload |
> | `bind [127.0.0.1]:8000: Address already in use` | an old tunnel is still open | `pkill -f 'ssh -f -N -L 8000'` and try again |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 6 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=35e2bb06" width="640" alt="Terminal recording: verify.sh ending with ALL CHECKS PASSED 16 of 16"></p>

```bash
sudo ./verify.sh
```

It checks your key, your config alias, the server's modes and settings, that the **running** server refuses passwords, the release checksum and `tunnel.txt`. Each line starts with `PASS` or `FAIL` and says what must be true. Keep going until it ends with **ALL CHECKS PASSED (16/16)**.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Level up (optional)

- **ssh-agent.** `eval "$(ssh-agent)"` and `ssh-add`. How does it save you typing your passphrase, and what is the risk of agent forwarding (`-A`)?
- **Jump host.** Add `ProxyJump` to a second `Host` block. When would you reach a server only through another one?
- **Fail2ban idea.** Search your server log for failed attempts. What would an automatic ban look like?

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=7a182aa5" width="640" alt="Terminal recording: teardown steps, then verify-teardown.sh ending with TEARDOWN VERIFIED 8 of 8"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `sudo ./teardown.sh`. It stops the lab SSH daemon and the dashboard and removes the `deploy` user and `/etc/clippy-lab`.
2. Close the tunnel if it is still open: `pkill -f 'ssh -f -N -L 8000'`.
3. Remove the `Host clippy-staging` block from **your own** `~/.ssh/config`: open it with `nano ~/.ssh/config`, delete the five lines of that block, save with `Ctrl+O`, `Enter`, `Ctrl+X`. Then run `ssh-keygen -R "[127.0.0.1]:2222"` to forget the lab server's host key. (Your key pair itself is yours to keep.)

Then run the proof:

```bash
sudo ./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `ssh_config_snippet`: the `Host clippy-staging` block from your `~/.ssh/config`, committed (never commit private keys)
- `tunnel.txt`: the response you got from the private dashboard through your tunnel

**Questions to answer**

1. Your key was refused at first. Paste the line from the server log that explained why, and the command that fixed it. Which `ssh` flag showed you the client side of the story?
2. What is the difference between your public key and your private key? Which file must never leave your machine, and what mode must it have?
3. You disabled password login. In which order did you do the steps so you could not lock yourself out, and what would you have done if you had locked yourself out of a real server?
4. Explain what `ssh -L 8000:127.0.0.2:9000 clippy-staging` does, who connects to whom, and why a tunnel is better than opening port 9000 in the firewall.
5. How did you verify the transferred file was intact? Paste the checksums on both sides.
6. Paste the output of `sudo ./verify.sh`. It must end with **ALL CHECKS PASSED**.
7. **Tear down.** Paste the output of `sudo ./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
