# SochSpace

### Your memories, connected.

**A personal memory and context workspace for everything you don't want to lose.**

SochSpace helps you capture, organize, search, and reconnect information from your digital life. Save webpages, screenshots, notes, documents, voice recordings, and useful snippets, then rediscover them through natural-language search and connected context.

Instead of searching through endless browser history, downloads, screenshots, and scattered notes, keep your information in one organized workspace.

<p align="center">
  <a href="https://ansh339412.github.io/sochspace-web/">
    <strong>Open SochSpace</strong>
  </a>
  &nbsp; · &nbsp;
  <a href="https://github.com/Ansh339412/sochspace-web/releases">
    <strong>Downloads & Releases</strong>
  </a>
  &nbsp; · &nbsp;
  <a href="https://github.com/Ansh339412/sochspace-web/issues">
    <strong>Report an Issue</strong>
  </a>
</p>

---

## Contents

- [What is SochSpace?](#what-is-sochspace)
- [Why SochSpace?](#why-sochspace)
- [Platform availability](#platform-availability)
- [Getting started](#getting-started)
- [Understanding the website](#understanding-the-website)
- [Website controls and interactions](#website-controls-and-interactions)
- [Soch Search](#soch-search)
- [Memory Constellation](#memory-constellation)
- [Browser extension](#browser-extension)
- [Android application](#android-application)
- [Synchronization and offline usage](#synchronization-and-offline-usage)
- [Account and privacy](#account-and-privacy)
- [Troubleshooting](#troubleshooting)
- [Technology stack](#technology-stack)
- [Run locally](#run-locally)
- [Project structure](#project-structure)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Credits](#credits)

---

## What is SochSpace?

SochSpace is a personal digital memory engine designed to preserve information together with its context.

A saved item is more than a piece of content. It can retain:

| Context | Meaning |
|---|---|
| What | The actual content you saved |
| Where | Its original URL or source |
| When | When it was captured |
| Why | Your reason or notes, when provided |
| Connected to | Related memories, projects, and topics |

For example, imagine finding a useful website while researching a project. A few weeks later, you remember the idea but not the website's name.

With SochSpace, you can search for what you remember rather than needing to remember the exact filename or URL.

**The idea is simple: preserve information today, recover its context tomorrow.**

## Why SochSpace?

Information is everywhere:

- Browser bookmarks.
- Screenshots in your gallery.
- Downloaded documents.
- Notes scattered across applications.
- Important webpages.
- Conversations and research material.
- Voice notes and ideas.

The problem isn't always saving information. It's finding it again when you need it.

SochSpace brings these workflows together through a connected memory workspace.

### Core capabilities

- Capture webpages and useful content.
- Save notes and ideas.
- Preserve screenshots and documents.
- Capture selected text through the browser extension.
- Record voice notes through the Android application.
- Organize memories into projects.
- Search using natural language.
- Explore relationships between saved information.
- Keep captures locally while offline and synchronize when supported connectivity is available.

---

## Platform availability

| Platform | Availability |
|---|---|
| Web application | Available |
| Chrome extension | Available as an unpacked development/release build |
| Microsoft Edge extension | Available as an unpacked development/release build |
| Native Android application | Under release preparation |
| Google Play Store | Coming soon |

**Official web application:**  
https://ansh339412.github.io/sochspace-web/

**GitHub releases:**  
https://github.com/Ansh339412/sochspace-web/releases

The Android application is being prepared for public distribution. Google Play Store availability will be announced when the release is approved and published.

---

# Getting started

## 1. Open SochSpace

Visit:

https://ansh339412.github.io/sochspace-web/

Use the available sign-in options to access your workspace.

If this is your first time using SochSpace:

1. Open the web application.
2. Sign in or create an account.
3. Complete the initial onboarding.
4. Open the capture interface.
5. Save your first memory.
6. Visit your Library to view saved information.
7. Try Soch Search to rediscover it.

Your cloud-backed data is associated with your authenticated account. Local-only data and cloud-synchronized data should be understood separately.

---

# Understanding the website

SochSpace is organized around a few primary areas.

## 1. Overview — Your workspace

The Overview is the starting point of your workspace.

It provides a summary of your saved information and quick access to important actions.

You can use it to:

- Get an overview of your memory collection.
- Access the primary capture workflow.
- Navigate to search and your Library.
- View the Memory Constellation where available.
- Continue working with your saved information.

The Overview is designed to help you return to your information without navigating through multiple applications.

## 2. Capture — Save what matters

Capture is the entry point for adding new information.

Depending on the available capture options, you can save:

- Text and personal notes.
- Webpage URLs.
- Useful information copied from elsewhere.
- Images and screenshots.
- Documents and supported attachments.

### Recommended capture workflow

1. Open Capture.
2. Choose the appropriate capture method.
3. Add the content or select the file.
4. Add a title or contextual note if useful.
5. Associate a project where appropriate.
6. Save the memory.
7. Verify it appears in your Library or Inbox.

Always check the supported file types and size limits shown by the application.

## 3. Inbox — Recently captured information

The Inbox is where you can review incoming and recently captured memories.

Use it to:

- Review recently saved items.
- Open individual memories.
- Check their available context.
- Organize them into projects.
- Identify content that needs further attention.

The Inbox is particularly useful when capturing information quickly and organizing it later.

## 4. Library — Your saved memories

The Library is your central collection of saved information.

It provides access to your saved memories and their available metadata.

A memory may include:

- Title.
- Content or extracted text.
- Capture date.
- Original source.
- Memory type.
- Project association.
- Attachments.
- Related information.

Open a memory to inspect its available details.

Your Library is intended to be the long-term home of your captured information, not simply a temporary list of recent items.

## 5. Explore — Soch Search

Explore provides access to Soch Search.

Instead of relying exclusively on exact keywords, you can describe the information you are trying to find.

Examples:

- "That website I saved while researching my Android project."
- "The screenshot containing the design reference."
- "Notes I captured last week."
- "The document related to my project."
- "Memories connected to web development."

Search results depend on the information actually stored and the indexing available for your account.

## 6. Memory Constellation — Explore connected context

The Memory Constellation provides a visual way to explore relationships between saved memories, projects, and topics.

It is designed to help you understand how information relates rather than presenting everything as an isolated list.

Depending on the available data, you can:

- Explore memory nodes.
- Inspect connections.
- Select a memory.
- Navigate through related context.

The visualization is a representation of available relationships. AI-suggested relationships must not be treated as user-confirmed facts unless explicitly confirmed.

## 7. Settings and Preferences

Settings contains the account and application preferences exposed by the current version.

Depending on the platform and configuration, this may include:

- Theme preferences.
- Account information.
- Application information.
- About and version details.
- Privacy and related preferences.

Some settings depend on backend configuration or supported functionality.

---

# Website controls and interactions

The following table explains the primary interaction patterns.

| Area | Action | Purpose |
|---|---|---|
| Main navigation | Select a section | Move between workspace areas |
| Overview | Open Capture | Start saving information |
| Capture | Select capture method | Choose what to save |
| Capture | Save | Create a memory |
| Inbox | Open a memory | Inspect captured information |
| Library | Select an item | View saved memory details |
| Explore | Enter a query | Search saved information |
| Search results | Select a result | Open the matching memory |
| Constellation | Select a node | Inspect a memory or relationship |
| Settings | Change an available preference | Customize the application |

### General interaction tips

- Use the main navigation to move between workspace sections.
- Use search when you remember the context but not the exact title.
- Add contextual notes during capture to improve future retrieval.
- Associate memories with projects when the relationship is clear.
- Check the original source when you need to verify where information came from.

The exact visible controls can vary with screen size and application version.

---

# Soch Search

**Search by what you remember, not just what you typed.**

Soch Search is the natural-language retrieval experience within SochSpace.

Traditional search often depends on exact words. Soch Search is designed to make information easier to rediscover through meaning, context, and available metadata.

### Example queries

| Query | What you are trying to find |
|---|---|
| "That website about database architecture" | A saved webpage |
| "My notes from last week" | Memories within a time period |
| "The screenshot with the UI reference" | An image or screenshot |
| "Something related to SochSpace development" | Project-related information |

### Search behavior

The search system can use available signals such as:

- Text matching.
- Semantic similarity.
- Memory metadata.
- Source type.
- Time-related filters.
- Project context.

Search quality depends on successful indexing and available cloud services.

### Search limitations

SochSpace cannot retrieve information that was never captured or successfully synchronized.

It also cannot guarantee a match when the original content is unavailable or indexing has not completed.

Always verify important information against its original source.

---

# Memory Constellation

The Memory Constellation is the visual exploration layer of SochSpace.

It represents relationships between information in your workspace.

Rather than treating every saved item as independent, it provides a way to navigate the context surrounding your memories.

### What it represents

- Memories.
- Projects.
- Topics.
- Relationships between available entities.

### Interaction

1. Open the Memory Constellation.
2. Explore the visible nodes.
3. Select a memory or relationship.
4. Inspect the available details.
5. Follow relevant connections.

### Accessibility

The visualization should be complemented by accessible alternatives for users who cannot or prefer not to interact with 3D graphics.

A visual graph is not a replacement for accessible navigation.

---

# Browser extension

## SochSpace Companion

The browser extension allows you to capture useful information while browsing without manually switching to the web application.

It supports Chromium-based browsers, including:

- Google Chrome.
- Microsoft Edge.

The extension uses Manifest V3 and a WXT-based implementation.

### Extension capabilities

Depending on the installed build and permissions:

- Capture the current webpage.
- Capture selected text.
- Capture links through the context menu.
- Extract readable webpage content.
- Preserve the original URL.
- Capture a visible screenshot after an explicit user action.
- Associate captured content with your SochSpace account.
- Queue captures when offline where supported.

### Install the extension manually

The extension is distributed as an unpacked browser extension.

**Step 1 — Download the project**

Download or clone the repository:

```bash
git clone https://github.com/Ansh339412/sochspace-web.git
cd sochspace-web
```

**Step 2 — Install dependencies**

```bash
npm install
```

**Step 3 — Build the extension**

Use the repository's configured extension build scripts.

For example, inspect `package.json` for the exact script names before running the Chrome or Edge production build.

The generated extension output is located in the WXT output directory, typically:

```text
.output/
```

For the Chrome Manifest V3 build, the generated directory is expected to be:

```text
.output/chrome-mv3/
```

Use the actual generated directory from your build if the configuration differs.

**Step 4 — Open Chrome extensions**

1. Open Google Chrome.
2. Visit:

```text
chrome://extensions
```

3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Choose the generated `chrome-mv3` directory.
6. Confirm that SochSpace Companion appears in your extensions list.

<details>
<summary>Microsoft Edge installation</summary>

1. Open Microsoft Edge.
2. Visit:

```text
edge://extensions
```

3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Choose the generated Edge-compatible extension directory.
6. Confirm that the extension is enabled.

</details>

### Connect your account

1. Open the extension.
2. Navigate to its sign-in interface.
3. Sign in using your SochSpace account.
4. Complete the authentication flow.
5. Return to the extension.
6. Verify that your account is connected.

Use the same account as your web application if you want captures associated with the same cloud workspace.

### How to capture a webpage

1. Open the webpage you want to save.
2. Open SochSpace Companion from the browser toolbar.
3. Review the available page information.
4. Choose the capture action.
5. Select a project if appropriate.
6. Confirm the capture.
7. Open the web application and verify the saved memory.

### Capture selected text

1. Select the relevant text on a webpage.
2. Open the browser context menu.
3. Choose the SochSpace capture action.
4. Review the selected content.
5. Confirm the capture.

### Capture a link

1. Right-click a link.
2. Select the SochSpace capture option.
3. Review the source information.
4. Save it to your workspace.

### Capture a screenshot

1. Open the webpage.
2. Open SochSpace Companion.
3. Select the screenshot capture action.
4. Review the screenshot preview.
5. Confirm that you want to save it.

Screenshot capture requires explicit user action.

### Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Alt + Shift + S` | Open the SochSpace side panel |
| `Alt + Shift + C` | Trigger quick capture |

Browser shortcut assignments can be changed through the browser's extension shortcuts settings.

### Extension permissions

The extension requests permissions needed for its capture and browser integration workflows.

These can include:

- `activeTab`
- `scripting`
- `storage`
- `contextMenus`
- `sidePanel`
- `commands`

Host permissions are scoped to the required application/backend domains and development environment.

The extension is not intended to monitor every webpage or collect browsing activity silently.

### Remove or disable the extension

1. Open `chrome://extensions` or `edge://extensions`.
2. Find SochSpace Companion.
3. Disable it or select Remove.

Removing the extension does not automatically mean your cloud memories are deleted. Manage saved data through the application and its supported account controls.

---

# Android application

## SochSpace for Android

The Android companion is designed around quick capture and reliable access to your memories.

It is a native Android application built with Kotlin and Jetpack Compose—not a WebView wrapper around the website.

### Planned and implemented workflows

- Capture content using Android's Share Sheet.
- Save quick notes.
- Record voice notes.
- Upload documents and supported attachments.
- Review pending uploads.
- Search saved information.
- Work with local captures when offline.
- Synchronize queued content when supported connectivity is restored.

### Android download

**Google Play Store: Coming soon.**

The public Play Store listing will be linked here once the application is published:

```text
[Google Play Store link — to be added after publication]
```

For early access, check the official GitHub Releases page:

https://github.com/Ansh339412/sochspace-web/releases

Only install an APK published as a verified, signed release by the project maintainer.

### Install from a GitHub APK release

Once a signed APK is published:

1. Open the official GitHub Releases page.
2. Select the latest stable Android release.
3. Read the release notes.
4. Download the APK asset.
5. Open the downloaded APK on your Android device.
6. If Android asks, allow installation from that source.
7. Review the installation prompt.
8. Install SochSpace.
9. Open the application.
10. Sign in with your existing SochSpace account.

**Security note:** Android may warn you when installing an application outside Google Play. Only install releases from the official repository and verify the publisher and release information. Do not install unsigned or unofficial APKs.

### Share content into SochSpace

Android's Share Sheet allows you to send supported content from other applications.

1. Open a webpage, document, image, or other supported content.
2. Tap the Android Share button.
3. Select SochSpace.
4. Review the incoming content.
5. Add context or a project where supported.
6. Save the capture.

### Quick Note

Use Quick Note to preserve an idea without navigating through the full capture workflow.

1. Open SochSpace.
2. Select Quick Note.
3. Enter your note.
4. Save it.
5. Verify it appears in your memory collection.

### Voice Note

Voice Notes allow you to record information directly from the Android application.

1. Open Voice Note.
2. Start recording.
3. Grant microphone permission when requested.
4. Record your note.
5. Stop the recording.
6. Save it.
7. Verify that the audio is preserved.

Microphone access should only be requested when you initiate a recording.

### Pending uploads

When connectivity is unavailable, supported captures can remain queued locally.

When the device reconnects, the upload worker can retry eligible operations.

Keep the application data intact while pending uploads remain. Do not clear application storage if you need to preserve unsynchronized captures.

---

# Synchronization and offline usage

SochSpace is designed to support local capture and cloud synchronization.

### How synchronization works

At a high level:

1. A user captures information.
2. The application stores supported capture data locally.
3. The capture is associated with the authenticated account where applicable.
4. The upload process sends eligible data to the backend.
5. Server-side processing handles supported indexing workflows.
6. Synchronized memories become available across supported clients.

### Offline behavior

Offline availability depends on the platform and operation.

| Operation | Offline behavior |
|---|---|
| Create supported local capture | Available where local storage is implemented |
| Queue pending uploads | Supported by the relevant clients |
| Cloud semantic search | Requires cloud connectivity |
| Upload attachments | Requires connectivity to complete |
| View locally stored data | Depends on the data already cached locally |

A queued item is not necessarily a synchronized item.

Check the application's upload status before assuming a capture has reached the cloud.

---

# Account and privacy

Your personal memories can contain sensitive information. Privacy and account separation are important parts of SochSpace.

### Account isolation

Cloud data is associated with authenticated users.

The backend uses Supabase authentication and Row Level Security policies to restrict access to authorized data.

### Storage

The application uses local storage for supported offline workflows and private cloud storage for supported uploaded assets.

### API credentials

- Public Supabase configuration may be used by client applications.
- Supabase service-role credentials must remain server-side.
- OpenAI API credentials must remain server-side.
- Never commit private keys, access tokens, service-role keys, or signing credentials.

### User-controlled capture

SochSpace Companion is designed for explicit capture actions.

It is not intended to silently monitor browser activity, continuously capture screenshots, or collect clipboard contents without user interaction.

### Data handling

Review the application's current privacy documentation and backend policies before storing highly sensitive information.

A public privacy policy should be provided before broad public distribution.

---

# Troubleshooting

## The website is not loading

- Check your internet connection.
- Reload the application.
- Try a supported modern browser.
- Check whether the service is temporarily unavailable.

## My memory is not appearing

- Confirm that the capture was saved successfully.
- Check your Inbox and Library.
- Verify that you are signed into the correct account.
- Check whether the item is still pending synchronization.
- Retry when connectivity is restored.

## Browser extension is not visible

- Confirm that Developer mode is enabled.
- Verify that you selected the generated extension directory, not the repository root.
- Confirm that the directory contains a valid `manifest.json`.
- Check the browser's extension error details.
- Rebuild the extension if its output directory is missing.

## Browser extension cannot sign in

- Check your connection.
- Verify that the web application and extension use the intended Supabase configuration.
- Check that the backend is reachable.
- Reopen the extension and retry authentication.

## APK cannot be installed

- Download the APK from the official release.
- Confirm that the file downloaded completely.
- Check Android's installation permission for the source.
- Verify that the release is signed and compatible with your device.
- Do not bypass security warnings for unknown APKs.

## Uploads are stuck

- Check connectivity.
- Reopen the application.
- Review the upload queue.
- Avoid clearing application data while unsynchronized items remain.

## Still experiencing problems?

Open an issue:

https://github.com/Ansh339412/sochspace-web/issues

Include:

- Platform and version.
- Browser or Android version.
- Steps to reproduce.
- Expected behavior.
- Actual behavior.
- Relevant error messages.

Never include passwords, authentication tokens, private keys, or personal memory content in public issues.

---

# Technology stack

SochSpace uses a multi-platform architecture.

| Area | Technology |
|---|---|
| Web application | React 19, TypeScript |
| Styling | Tailwind CSS |
| Animation | Motion |
| 3D visualization | Three.js, React Three Fiber, Drei |
| Browser extension | WXT, React, Manifest V3 |
| Android | Kotlin, Jetpack Compose |
| Local Android persistence | Room |
| Background work | WorkManager |
| Backend | Supabase |
| Database | PostgreSQL |
| Authentication | Supabase Auth |
| Asset storage | Supabase Storage |
| Semantic retrieval | pgvector and embedding-based search |
| Server-side processing | Supabase Edge Functions |

The architecture is designed to keep the web application, browser extension, and Android companion connected to the same underlying memory system.

---

# Run locally

## Prerequisites

- Node.js compatible with the repository's package configuration.
- npm.
- Git.
- Android Studio for Android development.
- Java version compatible with the Android Gradle configuration.

Check the repository's current configuration before selecting or changing tool versions.

## Clone the repository

```bash
git clone https://github.com/Ansh339412/sochspace-web.git
cd sochspace-web
```

## Install dependencies

```bash
npm install
```

## Configure environment variables

Create a local `.env` file using the required variable names documented by the project.

The existing client configuration may include:

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_PUBLISHABLE_KEY=
VITE_SUPABASE_GOOGLE_AUTH_ENABLED=
```

Use your own authorized Supabase project configuration.

Do not add service-role credentials, private API keys, or secrets to client-side environment variables.

## Start the development server

```bash
npm run dev
```

Use the local URL printed by Vite.

## Build the web application

```bash
npm run build
```

## Run tests

Inspect `package.json` for the repository's configured test and lint scripts.

For Android development, open:

```text
apps/android/
```

Use the included Gradle wrapper and Android Studio to build and test the native application.

---

# Project structure

The repository contains the web application, browser extension, and native Android companion.

```text
sochspace-web/
│
├── src/
│   ├── components/
│   │   ├── auth/
│   │   └── constellation/
│   ├── context/
│   ├── screens/
│   ├── search/
│   ├── sync/
│   └── ...
│
├── apps/
│   └── android/
│       └── app/
│
├── docs/
│   ├── ux/
│   └── ...
│
├── public/
├── supabase/
├── tests/
├── package.json
├── wxt.config.ts
└── README.md
```

This is a high-level overview. Exact folders and filenames may change as development continues.

---

# Roadmap

SochSpace is an actively evolving project.

| Area | Direction |
|---|---|
| Web experience | Continued UI/UX refinement |
| Memory retrieval | Better contextual and semantic search |
| Memory Constellation | Improved visualization and accessibility |
| Browser extension | More reliable capture workflows |
| Android | Public release preparation |
| Synchronization | Reliability and conflict handling |
| Accessibility | Consistent cross-platform experience |
| Distribution | Google Play Store publication |

### Upcoming milestone

**SochSpace for Android — Google Play Store release.**

The goal is to make the Android companion available through Google Play once release verification and publishing requirements are complete.

---

# Contributing

Suggestions, bug reports, and improvements are welcome.

If you want to contribute:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Run relevant tests.
5. Submit a pull request with a clear description.

For major changes, open an issue first so the implementation can be discussed.

Please avoid submitting credentials, private user data, or generated build artifacts.

---

# License

Check the repository's `LICENSE` file for the applicable licensing terms.

If no license is present, the repository should not be assumed to grant permission to reuse, modify, or redistribute its code.

---

# Credits

**SochSpace**

*Your memories, connected.*

Built with care by **Anshpreet Singh**.

- GitHub: https://github.com/Ansh339412
- LinkedIn: https://www.linkedin.com/in/anshpreet339412/
- Web application: https://ansh339412.github.io/sochspace-web/

If SochSpace sounds useful, explore the project, share feedback, and follow its development.

**Capture less friction. Recover more context.**
