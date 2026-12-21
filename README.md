# Developer Toolkit

Curated list of development tools and services, prioritizing free or low-cost options. Covers domains, development, deployment, monitoring, content, marketing, and local machine setup for solo developers and small teams.

## 📑 Table of Contents

- [🌐 Domain Services](#-domain-services)
- [☁️ Cloudflare Solo-Dev Stack (Summer 2026)](#️-cloudflare-solo-dev-stack-summer-2026)
- [🛠️ Core Development Services](#️-core-development-services)
- [🚀 Deployment & Monitoring](#-deployment--monitoring)
- [💻 Developer Productivity Tools](#-developer-productivity-tools)
- [📊 Content & Design](#-content--design)
- [📈 Marketing & Analytics](#-marketing--analytics)
- [🖥️ Local Environment Setup](#️-local-environment-setup)
- [🔧 Other Utilities](#-other-utilities)
- [📝 Notes](#-notes)
- [📜 License](#-license)

## 🌐 Domain Services

### Domain Price Comparison

- [TLD List](https://tld-list.com/) - Compare domain prices across registrars.

### Domain Purchase

- [Spaceship](https://www.spaceship.com/) - Transparent pricing, beginner-friendly.
- [Sav](https://www.sav.com/) - Affordable, high-value domains.
- [Regery](https://www.regery.com/) - User-friendly, supports multiple extensions.
- [Namecheap](https://www.namecheap.com/) - Free Whois privacy, budget-friendly.

## ☁️ Cloudflare Solo-Dev Stack (Summer 2026)

A capability-to-product map for building an entire application on Cloudflare as a solo developer or small team. Reference demos: [cf-demos.yusuke.run](https://cf-demos.yusuke.run/).

| Capability | Cloudflare Product |
| --- | --- |
| Web app | [Workers](https://developers.cloudflare.com/workers/) |
| Object storage | [R2](https://developers.cloudflare.com/r2/) |
| SQL database | [D1](https://developers.cloudflare.com/d1/) |
| Key-value store | [KV](https://developers.cloudflare.com/kv/) |
| Session / stateful coordination | [Durable Objects](https://developers.cloudflare.com/durable-objects/) |
| Scheduled / cron jobs | [Cron Triggers](https://developers.cloudflare.com/workers/configuration/cron-triggers/) |
| Message queues | [Queues](https://developers.cloudflare.com/queues/) |
| Retries, sleeps & long-running tasks | [Workflows](https://developers.cloudflare.com/workflows/) |
| Email receiving & sending | [Email Routing](https://developers.cloudflare.com/email-routing/) (+ Workers `send_email` binding, sending is paid) ¹ |
| Rate limiting | [Rate Limiting](https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/) |
| AI inference | [Workers AI](https://developers.cloudflare.com/workers-ai/) |
| Vector database | [Vectorize](https://developers.cloudflare.com/vectorize/) |
| Headless browser | [Browser Rendering](https://developers.cloudflare.com/browser-rendering/) ² |
| Image resizing | [Images](https://developers.cloudflare.com/images/) |
| Feature flags | No native product — roll your own with [KV](https://developers.cloudflare.com/kv/) or a third party ³ |
| Caching | [Cache API](https://developers.cloudflare.com/workers/runtime-apis/cache/) |
| Backend framework | [Hono](https://hono.dev/) |

**Notes**

1. `Email Routing` handles inbound forwarding; outbound sending is done via the Workers `send_email` binding (routed through Email Routing, capabilities are limited). There is no standalone "Email Sending" product. **Outbound sending requires a paid plan** — inbound routing is free.
2. Cloudflare's headless-browser product is **Browser Rendering** (not "Browser Run").
3. Cloudflare has no first-party feature-flags service (there is no product named "Flagship"); flags are typically implemented on top of KV or an external provider such as Flagsmith.

## 🛠️ Core Development Services

### Databases

- 🟡 [Supabase](https://supabase.com/) - Open-source PostgreSQL with authentication and real-time features.
- 🟡 [Turso](https://turso.tech/) - Lightweight SQLite for edge computing.
- 🟡 [Neon](https://neon.com/) - Serverless PostgreSQL, highly scalable.

### Caching

- 🟡 [Upstash](https://upstash.com/) - Serverless Redis and Kafka for lightweight projects.

### Messaging

- 🟡 [CloudAMQP](https://www.cloudamqp.com/) - Managed RabbitMQ, free tier with limited resources for message queues.

### Authentication

- 🟡 [Supabase](https://supabase.com/) - Integrated, easy-to-use authentication.
- 🟡 [Clerk](https://clerk.dev/) - Modern auth with rich UI components.
- 🟡 [Auth0](https://auth0.com/) - Robust, supports 7,000 active users.

### Storage

- 🟢 [Cloudflare R2](https://developers.cloudflare.com/r2/)

## 🚀 Deployment & Monitoring

### Deployment Platforms

- 🟢 [Cloudflare](https://cloudflare.com/) - Global CDN with edge computing, supports static sites and serverless functions.
- 🟢 [Vercel](https://vercel.com/) - Top choice for frontend, seamless integration.
- 🟢 [Render](https://render.com/) - Supports static sites and backend services.
- 🟢 [Netlify](https://www.netlify.com/) - Ideal for JAMstack projects.

### Error Monitoring

- 🟢 [Sentry](https://sentry.io/) - Real-time error tracking with ample event quota.

### Log Services

- 🟢 [Axiom](https://axiom.co/) - Efficient log analysis for startups.

### User Behavior Analytics

- 🟢 [Clarity](https://clarity.microsoft.com/) - Free heatmaps and behavior analytics.
- 🟡 [Mixpanel](https://mixpanel.com/) - In-depth event tracking, supports 100K monthly users.

## 💻 Developer Productivity Tools

### Code Management

- 🟢 [GitHub](https://github.com/)
- 🟢 [GitLab](https://gitlab.com/)

### Code Editors

- 🟢 [VS Code](https://code.visualstudio.com/) - The open source AI code editor.
- 🟢 [Google Colab](https://colab.research.google.com/) - Free Jupyter Notebook.

### AI Assistance

- [ChatGPT](https://chat.openai.com/) - General-purpose AI for Q&A and code.
- [Claude](https://claude.ai/) - Conversational AI for complex tasks.
- [Deepseek](https://www.deepseek.com/) - Efficient code generation.
- [Copilot](https://github.com/features/copilot/) - AI-powered code completion.
- [Tabnine](https://www.tabnine.com/) - Privacy-friendly code completion.

## 📊 Content & Design

### CMS

- 🟢 [Sanity](https://www.sanity.io/) - Modern headless CMS, highly flexible.
- 🟢 [Keystatic](https://www.keystatic.com/) - Lightweight CMS for static sites.
- 🟢 [Strapi](https://strapi.io/) - Open-source headless CMS, self-hosted.

### Design Tools

- 🟢 [Figma](https://www.figma.com/) - Leading collaborative design tool.

### Note-Taking Tools

- 🟢 [Obsidian](https://obsidian.md/) - Local-first, bi-directional linking.
- 🟢 [Notion](https://www.notion.so/) - All-in-one notes and collaboration.
- 🟢 [Lark](https://www.feishu.cn/) - Team collaboration and docs.
- 🟢 [Logseq](https://logseq.com/) - Open-source notes with bi-directional linking.

## 📈 Marketing & Analytics

### Email Services

- 🟢 [Resend](https://resend.com/) - Simple email API for developers.
- 🟢 [Cloudflare Email Routing](https://www.cloudflare.com/products/email-routing/) - Free email forwarding.
- 🟡 [SendGrid](https://sendgrid.com/) - 100 free emails/month for automation.

### Web Analytics

- 🟢 [Google Analytics](https://analytics.google.com/) - Comprehensive website analytics.
- 🟢 [Openpanel](https://www.openpanel.io/) - Lightweight analytics tool.
- 🟢 [PostHog](https://posthog.com/) - Open-source analytics platform.
- 🟡 [Plausible](https://plausible.io/) - Privacy-friendly, lightweight analytics.

### SEO Tools

- 🟢 [Google Trends](https://trends.google.com/) - Keyword trend analysis.
- [Ahrefs](https://ahrefs.com/) - Professional SEO and competitor analysis.
- [SEMrush](https://www.semrush.com/) - Comprehensive SEO and marketing insights.
- 🟢 [Ubersuggest](https://neilpatel.com/ubersuggest/) - Free keyword research tool.

## 🖥️ Local Environment Setup

Software lineup and system setup notes for macOS and Windows, useful when migrating to a new device or reinstalling.

### General Apps

- [WeChat](https://weixin.qq.com/)
- [Telegram](https://telegram.org/)
- [Chrome](https://www.google.com/chrome/) - Primary browser.
- [Raycast](https://www.raycast.com/) - Launcher and productivity hub.
- [Warp](https://www.warp.dev/) - Primary terminal emulator with AI-assisted commands.
- [VS Code](https://code.visualstudio.com/) - Primary IDE.
- [Cursor](https://cursor.com/) - Gradually replacing VS Code.
- [JetBrains Toolbox](https://www.jetbrains.com/toolbox-app/)
  - [IntelliJ IDEA](https://www.jetbrains.com/idea/) - Mainly for backend code.
- [Docker Desktop](https://www.docker.com/) - Containers and image management.
- [DBeaver](https://dbeaver.io/) - Database client.
- [Postman](https://www.postman.com/) - API debugging and testing.
- [Snipaste](https://snipaste.com/) - Screenshot and pin-to-screen tool.

### macOS

- [Homebrew](https://brew.sh/) - Package manager (`brew install`).
  - [smartmontools](https://apple.stackexchange.com/questions/135565/how-do-i-get-detailed-smart-disk-information-on-os-x-mavericks-or-later) - Disk health diagnostics.
  - [tig](https://jonas.github.io/tig/doc/manual.html) - Friendlier git history viewer.
  - [trash](https://hasseg.org/trash/) - Safer alternative to `rm -rf`.
  - [tree](https://sourabhbajaj.com/mac-setup/iTerm/tree.html) - Display directory tree.
- [Surge](https://nssurge.com/) - Network management.
- [CleanMyMac](https://cleanmymac.com/) - System cleanup.
- [App Cleaner & Uninstaller](https://app-cleaner.com/) - Application uninstaller.
- [IINA](https://iina.io/) - Video player.
- [Downie](https://software.charliemonroe.net/downie/) - Video downloader.
- [Keka](https://www.keka.io/) - Archive utility.
- [iStat Menus](https://bjango.com/mac/istatmenus/) - System monitoring.
- [1Password](https://1password.com/) - Password manager.
- [ReMynd](https://remyndai.com) - macOS desktop app that gives your computer local photographic memory for you and your AI agents. Captures focused windows and runs local audio transcription on your Mac, stored on your computer by default.

### Windows

- [WSL2](https://docs.microsoft.com/en-us/windows/wsl/install) - Linux subsystem for Windows.
  - [Ubuntu](https://ubuntu.com/) - Ubuntu 24.04 LTS.
- [v2rayN](https://github.com/2dust/v2rayN) - Network proxy client.
- [TortoiseGit](https://tortoisegit.org/) - Windows shell interface for Git.
- [Fiddler Everywhere](https://www.telerik.com/fiddler) - HTTP traffic capture.
- [macOS-cursor](https://zhutix.com/ico/macos-cursor-21/) - Mouse cursor theme.
- [PotPlayer](https://potplayer.info/) - Video player.

### Development Environment

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) - `npm install -g [pkg]`
  - [nvm](https://github.com/nvm-sh/nvm)
  - [nvm-windows](https://github.com/coreybutler/nvm-windows)
  - [pnpm](https://pnpm.io/) - Drop-in replacement for npm.
  - [serve](https://github.com/vercel/serve) - Static file serving and directory listing.
- [Python](https://www.python.org/)
- [Go](https://go.dev/)
- [Rust](https://www.rust-lang.org/)
  - [Visual Studio C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) - Required to compile C/C++ code on Windows.
- [Java](https://www.java.com/)
  - [JDK](https://adoptium.net/)
  - [Maven](https://maven.apache.org/)

### Misc

- Wallpaper: [wallhaven](https://wallhaven.cc/w/5w2wz9)

## 🔧 Other Utilities

### Task Management

- 🟢 [Notion](https://www.notion.so/) - Flexible task and project management.
- 🟢 [Lark](https://www.feishu.cn/) - Team collaboration and tasks.
- 🟢 [ClickUp](https://clickup.com/) - Feature-rich with strong free plan.

### Payment Services

- 🟢 [Stripe](https://stripe.com/) - Global payment solution.
- 🟡 [Paddle](https://www.paddle.com/) - Ideal for SaaS, handles global taxes.

## 📝 Notes

- **Free-First Focus**: Prioritizes tools with free tiers or credits for budget-conscious developers.
- **Regular Updates**: Free policies may change; check limits (e.g., Cloudflare R2, Supabase) periodically.
- **Suggestions**: Tailor tools to project scale (solo, small team, enterprise) or tech stack (frontend, backend, full-stack).
- **Badge Compatibility**: Uses 🟢 for fully free tools and 🟡 for free credit/trial to ensure Markdown compatibility.

## 📜 License

[MIT](./LICENSE) License &copy; 2025-PRESENT [wudi](https://github.com/WuChenDi)
