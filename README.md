# Code From Anywhere

I built an 839-line travel guide from my phone, 2,000 miles from my computer, before my wife woke up.

This repo shows you how to set up the same thing: a home Mac that's always on, always reachable, with an AI assistant that remembers everything you were working on. SSH in from your phone, pick up where you left off, ship something real.

**The result**: [hr-ar.github.io/belize-golf-cart-guide](https://hr-ar.github.io/belize-golf-cart-guide/)

---

## The Story

My wife is pregnant and my son turns 2 next month. I left the laptop at home and took the family to Belize.

Then the morning of our flight, it hit me: we're headed to a tiny Caribbean island the week before Easter with a toddler. No car rental agencies. The only way to get around is a golf cart. And every travel forum says the same thing -- book early or walk.

I grabbed my phone, opened my SSH app, and connected to my Mac mini sitting in my house 2,000 miles away. My terminal session was still running from three days earlier. Claude Code (Anthropic's AI coding assistant) was right where I left it -- full project context, all my tools loaded.

Within a few minutes it had researched every rental company on the island, built a comparison page with pricing and scam warnings sourced from real reviews, and reached out to the top 3 rental companies. I published the result as a GitHub Pages site my wife could bookmark on her phone.

The whole thing took about 8 minutes. She was still asleep.

Two of the three companies turned out to be closed on Sundays and holidays. If I'd waited until we landed, we would have been walking the island with a stroller in 90-degree heat.

---

## Architecture

```
  YOUR PHONE (anywhere)                        YOUR HOME MAC (always on)
 +---------------------+                      +----------------------------------+
 |                     |                      |  Mac mini / Mac Studio / iMac    |
 |  Termius (SSH)      |                      |                                  |
 |  or any terminal    |---[ Tailscale ]----->|  tmux (persistent sessions)      |
 |                     |   WireGuard VPN      |    |                             |
 +---------------------+   encrypted          |    +-- Claude Code (AI CLI)      |
                           NAT-traversing     |    |     +-- project memory      |
                           zero config        |    |     +-- MCP tools           |
                                              |    |     +-- web research        |
 +---------------------+                      |    |     +-- iMessage bridge     |
 |                     |                      |    |     +-- file system         |
 |  VNC Viewer (opt)   |                      |    |     +-- GitHub integration  |
 |  for GUI access     |---[ Tailscale ]----->|    |                             |
 |                     |                      |    +-- your other projects...    |
 +---------------------+                      |                                  |
                                              |  Screen Sharing / VNC (optional) |
                                              |    +-- Chrome + extensions       |
                                              |    +-- Claude in Chrome          |
                                              +----------------------------------+
```

**What's encrypted**: Everything. Tailscale uses WireGuard under the hood. All traffic between your phone and your Mac is end-to-end encrypted, even on hotel WiFi.

**What's persistent**: Your tmux sessions survive network drops, SSH disconnects, and even closing the terminal app. Come back hours or days later and your session is exactly where you left it.

**What's exposed to the internet**: Nothing. No port forwarding. No dynamic DNS. No public IP. Tailscale handles NAT traversal automatically. Your Mac is invisible to the open internet.

---

## What You Need

| Component | What | Cost | Why |
|-----------|------|------|-----|
| **Home Mac** | Mac mini, Mac Studio, iMac, or any Mac left at home | $599+ | Always-on macOS host. Apple Silicon sips power (~7W idle for Mac mini). |
| **Tailscale** | Mesh VPN built on WireGuard | Free (personal, up to 100 devices) | Encrypted remote access without port forwarding. Works through any NAT. |
| **tmux** | Terminal multiplexer | Free | Sessions that survive disconnects. Come back days later, everything's there. |
| **Claude Code** | Anthropic's AI coding CLI | API key or Claude Max subscription | AI assistant with persistent project memory, tool use, and web research. |
| **Termius** | SSH client for iPhone/Android | Free tier works | Mobile terminal with key management and Tailscale-friendly networking. |
| **SSH keys** | Public key authentication | Free | Passwordless login. More secure than passwords. |

**Optional (for browser/GUI access)**:

| Component | What | Cost | Why |
|-----------|------|------|-----|
| **VNC / Screen Sharing** | Built into macOS | Free | See your Mac's desktop remotely. Useful for browser automation. |
| **Claude in Chrome** | Chrome extension by anthropic | Free | Lets Claude Code control Chrome -- fill forms, research pages, interact with web apps. |

---

## How It Works

### Tailscale: Your Private Network

Traditional remote access means port forwarding, dynamic DNS, firewall rules, and hoping your ISP doesn't block incoming connections. Tailscale replaces all of that.

It creates a private mesh network between your devices using [WireGuard](https://www.wireguard.com/) (a modern, audited VPN protocol). Each device gets a stable IP address (like `100.x.y.z`) that works from anywhere -- your home, a coffee shop, an island in Belize.

- **No port forwarding**: Tailscale punches through NATs automatically
- **No dynamic DNS**: Your Mac's Tailscale IP never changes
- **No firewall config**: Only your devices can see each other
- **Works on cellular**: Your phone's LTE/5G connection works fine

### tmux: Sessions That Never Die

When you SSH into a remote machine and your connection drops, everything you were running dies. tmux solves this.

tmux runs a server process on your Mac. Your terminal sessions live inside tmux, not inside your SSH connection. If SSH drops, tmux keeps running. Reconnect and reattach -- everything is exactly where you left it.

This is the key to the "pick up where you left off" workflow. I SSH'd into a tmux session that had been running for three days. Claude Code was mid-project with all context loaded.

**The mental model**: Think of tmux as a TV that stays on even when you turn off the remote. The show keeps playing. Pick up the remote later and you're right where you were.

### Claude Code: AI With Memory

[Claude Code](https://docs.anthropic.com/en/docs/claude-code) is Anthropic's CLI tool for working with Claude. What makes it different from a chatbot:

- **Project context**: It reads your project files, understands your codebase, and remembers previous conversations within a session
- **Tool use (MCP)**: It can run shell commands, read/write files, search the web, interact with APIs, and control applications
- **Persistent sessions**: Inside tmux, a Claude Code session stays alive indefinitely. All your conversation history and project context is right there

In the Belize scenario, Claude Code had access to:
- **Web research**: Searching TripAdvisor, Google Maps, travel forums for rental companies
- **File system**: Creating and editing the HTML guide
- **iMessage**: Sending messages to rental companies via macOS Messages app
- **GitHub**: Deploying the finished guide to GitHub Pages

It wasn't a generic chatbot answering questions. It was an AI with tools, working inside my actual development environment, with full context of what I needed.

### Screen Sharing + Claude in Chrome (Optional)

Sometimes you need a browser. macOS has built-in screen sharing (VNC) that works over Tailscale. From your phone or tablet, you can see and control your Mac's desktop.

[Claude in Chrome](https://chromewebstore.google.com/detail/claude-in-chrome/) is a Chrome extension that lets Claude Code interact with web pages -- clicking buttons, filling forms, reading page content. Combined with VNC, you get browser automation accessible from anywhere.

---

## Quick Start

Total setup time: ~30 minutes.

### Step 1: Enable Remote Login on Your Mac

System Settings > General > Sharing > Remote Login > ON

This enables the SSH server. Only needed once.

```bash
# Verify it's running
sudo systemsetup -getremotelogin
# Should output: Remote Login: On
```

### Step 2: Set Up SSH Key Authentication

On your Mac (the server):

```bash
# If you don't already have an SSH key
ssh-keygen -t ed25519 -C "your-email@example.com"

# The key pair is now at ~/.ssh/id_ed25519 (private) and ~/.ssh/id_ed25519.pub (public)
```

If you'll also SSH from another computer (laptop, desktop), copy the public key:

```bash
# From the OTHER computer, copy your key to the Mac
ssh-copy-id user@your-mac-ip
```

For phone access, you'll import the key into Termius in Step 7.

### Step 3: Install Tailscale

```bash
# Install via Homebrew
brew install --cask tailscale

# Or download from https://tailscale.com/download/mac
```

Open Tailscale, sign in, and note your Mac's Tailscale IP address. It'll look like `100.x.y.z`. This is the address you'll use to connect from anywhere.

Install Tailscale on your phone too (App Store / Play Store). Sign in with the same account.

### Step 4: Install tmux

```bash
brew install tmux
```

Create a config file for a better experience:

```bash
cat > ~/.tmux.conf << 'EOF'
# Enable mouse support (scrolling, clicking panes)
set -g mouse on

# Longer scrollback buffer (default is 2000)
set -g history-limit 50000

# Start window numbering at 1
set -g base-index 1

# Show session name in status bar
set -g status-left '[#S] '

# Don't rename windows automatically
set -g allow-rename off

# Better colors
set -g default-terminal "screen-256color"
EOF
```

(This config is also available as [`tmux.conf.example`](tmux.conf.example) in this repo.)

### Step 5: Install Claude Code

```bash
# Install globally
npm install -g @anthropic-ai/claude-code

# Authenticate (opens browser)
claude

# Follow the prompts to sign in
```

You need either a Claude API key or a Claude Max subscription ($100/month for unlimited usage).

### Step 6: Create a Persistent tmux Session

```bash
# Create a named session
tmux new -s work

# You're now inside tmux. Start Claude Code:
claude

# To detach (leave running in background): press Ctrl+B, then D
# To reattach later: tmux attach -t work
```

Your Claude Code session now survives SSH disconnects. Close your terminal, shut your laptop, fly to another country. Come back and run `tmux attach -t work`.

### Step 7: Set Up Your Phone (Termius)

1. Install [Termius](https://termius.com/) on your iPhone/Android
2. Install Tailscale on your phone and sign in with the same account
3. In Termius, add a new host:
   - **Hostname**: Your Mac's Tailscale IP (`100.x.y.z`)
   - **Username**: Your macOS username
   - **Authentication**: Import your SSH private key (`id_ed25519`)
4. Connect and verify you can reach your Mac

### Step 8: Test the Full Loop

From your phone:

```
1. Open Termius
2. Connect to your Mac via Tailscale IP
3. Run: tmux attach -t work
4. You should see Claude Code exactly where you left it
5. Ask it something: "What project were we working on?"
```

If that works, you're done. You can now code from anywhere.

### Step 9 (Optional): Enable Screen Sharing

For GUI access (browser, desktop apps):

System Settings > General > Sharing > Screen Sharing > ON

From your phone/tablet, use any VNC client and connect to your Mac's Tailscale IP. The connection is encrypted through Tailscale -- no additional VPN needed.

### Step 10 (Optional): Claude in Chrome

Install the [Claude in Chrome](https://chromewebstore.google.com/detail/claude-in-chrome/) extension on the Chrome browser running on your Mac. When you connect via VNC, Claude Code can interact with Chrome -- reading pages, clicking links, filling forms.

This is how the Belize golf cart research worked: Claude Code searched the web, read review pages, and extracted pricing data -- all through the browser running on my Mac at home.

---

## tmux Survival Guide

If you've never used tmux, here's what you need:

**Concepts**:
- A **session** is a workspace. You can have multiple sessions (e.g., "work", "personal").
- A **window** is a tab within a session. Each window has its own terminal.
- A **pane** is a split within a window.

**Essential commands**:

| Action | Command |
|--------|---------|
| Create new session | `tmux new -s name` |
| Detach (leave running) | `Ctrl+B`, then `D` |
| Reattach to session | `tmux attach -t name` |
| List sessions | `tmux ls` |
| Kill a session | `tmux kill-session -t name` |
| New window | `Ctrl+B`, then `C` |
| Switch windows | `Ctrl+B`, then window number |
| Split horizontally | `Ctrl+B`, then `"` |
| Split vertically | `Ctrl+B`, then `%` |
| Scroll up | `Ctrl+B`, then `[` (then arrow keys, `q` to exit) |

**The only three you really need**: `tmux new -s work`, `Ctrl+B D` (detach), `tmux attach -t work` (reattach).

---

## Security Model

This setup is **more secure** than common alternatives:

| Approach | Open Ports | Public IP Exposed | Auth | Encryption |
|----------|-----------|-------------------|------|------------|
| **This setup (Tailscale + SSH)** | Zero | No | SSH keys + Tailscale identity | WireGuard (end-to-end) |
| Port forwarding | 22+ | Yes | SSH keys (if configured) | SSH only |
| ngrok | Zero | Tunnel endpoint public | Token-based | TLS |
| Cloud VM | 22+ | Yes | SSH keys (if configured) | SSH only |
| TeamViewer/AnyDesk | Zero | Relay server | Password/2FA | Proprietary |

**Why Tailscale is the right choice**:
- Built on [WireGuard](https://www.wireguard.com/), an audited, minimal VPN protocol
- Your Mac has zero ports open to the public internet
- Only devices signed into your Tailscale account can reach your Mac
- Traffic is end-to-end encrypted, even on untrusted WiFi
- No relay servers for most connections (direct peer-to-peer via STUN/DERP)

**Additional hardening**:
- Disable password authentication for SSH (key-only)
- Enable macOS firewall with stealth mode
- For a full macOS security guide, see [HR-AR/mac-threat-intel](https://github.com/HR-AR/mac-threat-intel)

```bash
# Disable SSH password auth (key-only)
sudo sed -i '' 's/^#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo sed -i '' 's/^PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo launchctl stop com.openssh.sshd
sudo launchctl start com.openssh.sshd
```

---

## Case Study: The Belize Golf Cart Guide

**Situation**: Family trip to Caye Caulker, Belize. Easter week. Toddler. No car rentals on the island. Golf carts are the only transportation, and they book out during holidays.

**What I did**: The morning of our flight, I opened Termius on my iPhone, SSH'd into my Mac mini through Tailscale, reattached to my tmux session, and told Claude Code what I needed.

**What Claude Code did** (in about 8 minutes):
- Researched every golf cart rental company on Caye Caulker
- Cross-referenced TripAdvisor reviews, Google Maps listings, and travel forums
- Built a comparison with real pricing (BZ$400-650 for 4 days)
- Identified scam patterns from negative reviews (phantom damage charges, bait-and-switch pricing)
- Generated a complete HTML travel guide with rental comparisons, scam warnings, restaurant picks, and a day-by-day plan
- Deployed it to GitHub Pages

**The result**: [hr-ar.github.io/belize-golf-cart-guide](https://hr-ar.github.io/belize-golf-cart-guide/) -- 839 lines of HTML, mobile-friendly, bookmarked on my wife's phone for the entire trip.

**What surprised me**: Two of the three top-rated companies were closed on Sundays and holidays. The research caught that from TripAdvisor hours, not Google listings. If I'd waited until we landed on a Sunday, we would have been walking the island with a stroller in 90-degree heat.

---

## What Claude Code Had Access To

This section explains what made the AI useful in this scenario. It wasn't just a chatbot -- it was an AI with tools running in my actual development environment.

### MCP (Model Context Protocol) Tools

Claude Code can use [MCP tools](https://docs.anthropic.com/en/docs/claude-code/mcp) -- plugins that give it access to external systems:

| Tool | What It Does |
|------|-------------|
| **Web Research** | Searches the internet, reads web pages, extracts data |
| **File System** | Creates, reads, and edits files on your Mac |
| **Shell Commands** | Runs terminal commands (git, npm, python, etc.) |
| **iMessage** | Sends messages through macOS Messages app |
| **GitHub** | Creates repos, pushes code, manages Pages deployments |
| **Chrome** | Interacts with web pages via Claude in Chrome extension |

### Project Context (CLAUDE.md)

Claude Code reads a `CLAUDE.md` file in your project directory. This file tells it about your project, your preferences, your tools, and your workflow. It's like institutional memory -- the AI knows what you were working on, how you work, and what tools are available.

When I reconnected from Belize, Claude Code already knew:
- My project structure and file conventions
- My MCP tools and how to use them
- My previous research context

For a deep dive on setting this up, see [HR-AR/claude-code-brain-file-guide](https://github.com/HR-AR/claude-code-brain-file-guide).

### Session Persistence via tmux

Because the Claude Code process was running inside tmux, the AI session never died. It had full conversation history from previous interactions. No re-explaining context, no re-loading tools. I just picked up where I left off.

---

## Related Repos

| Repo | What It Covers |
|------|---------------|
| [HR-AR/mac-threat-intel](https://github.com/HR-AR/mac-threat-intel) | macOS security hardening using hacker threat intelligence |
| [HR-AR/claude-code-brain-file-guide](https://github.com/HR-AR/claude-code-brain-file-guide) | How to write a CLAUDE.md that gives Claude Code project memory |
| [HR-AR/claude-code-skills](https://github.com/HR-AR/claude-code-skills) | Custom skills for Claude Code (research, orchestration, quality) |
| [HR-AR/belize-golf-cart-guide](https://github.com/HR-AR/belize-golf-cart-guide) | The travel guide built from a phone in this case study |

---

## License

MIT -- do whatever you want with this.

---

Built with [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (Anthropic Opus 4.6) -- from a Mac mini in Texas, controlled from an iPhone in Belize.
