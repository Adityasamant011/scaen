# Scaen Privacy Policy

Last updated: 5 December 2026

## The short version

Scaen runs on your Mac, and **your footage, projects and exports never leave it through Scaen.** Scaen checks that your copy has a beta
licence by talking to the Scaen licence server; what that server holds is listed below. Usage counts and crash reports are **off unless you
turn them on**. There is no advertising, no tracking and no password.

## Who is responsible

Scaen is published by **Aditya Samant**, Tømmerupvej 20, Copenhagen, Denmark, who is the controller of the little personal data described here. Email [hello@scaen.app](mailto:hello@scaen.app).

## What stays on your computer

Your projects, media, exports, settings and downloaded models are stored on your Mac. Keys you enter for optional services are stored encrypted by macOS and never inside a project, a log or
a diagnostic report. Scaen's local connection point for agents listens only on your own computer (127.0.0.1) and requires a secret token.

Scaen also keeps, on your Mac only:

- a short list of what connected agents said they had to do outside Scaen, shown in the Agent panel (it refuses text that looks like a key or password);
- how loud your sound files are, measured on your Mac when you set a rule that lowers music under speech;
- what you or your agent record about where footage came from, the narration's word timings and any project data, all inside the project;
- a "recipe" when you or your agent save one with an imported file: the tool, settings or code that made it. A recipe is part of the project, so it goes with the project if you share it. Scaen never runs one.

## When Scaen connects to the internet

Only when you ask it to, with two exceptions: Scaen checks your licence, and looks for a newer version, by itself.

| What | Why | To whom |
|---|---|---|
| Checking your beta licence | Automatically when Scaen starts and every six hours, and when you activate or release a Mac. It cannot be turned off | The Scaen licence server, run on Cloudflare: your licence, a random install id, a label made of your Mac's chip and macOS version, and the app version |
| Looking for a new version of Scaen | Automatically when Scaen starts and every few hours; turn it off in Settings (Help, Check for Updates works either way). The file is signed, and an update is downloaded only when you choose it, or when you have switched on installing on exit | GitHub (github.com): a small file naming the newest version; GitHub sees your IP address, as any website does, and nothing about you or your projects is sent |
| Downloading models and runtimes (speech, voices, vision) | You pressed Set up, or chose a model | GitHub release downloads and Hugging Face |
| Searching stock photos and videos | You searched in the Media Library | Pexels and Openverse (Pexels needs your key) |
| Creating a voiceover with ElevenLabs | You chose it and entered a key | ElevenLabs (the script text) |
| Generating with Higgsfield | You chose it and entered a key | Higgsfield (your prompt) |
| Posting a video to YouTube or TikTok | You connected the account and pressed Post | The platform you chose (YouTube, which is Google, or TikTok): the video file, its title and caption, your choices, and the sign-in token Scaen received from that platform. Scaen never sees your password and keeps the token only on your Mac, encrypted by macOS. Disconnect in Settings, Connections, and revoke access in the platform's own settings, at any time |
| Showing your YouTube channel statistics | You connected your channel and allowed reading, then opened Channel statistics (or an agent you allowed asked for them) | YouTube (Google): requests about your own channel, with your sign-in token |
| Opening a bug report | You pressed Help, then Report an issue | GitHub, in your browser, with the app version and OS, which you can edit before sending |

Those companies handle your data under their own policies. Scaen sends them nothing else.

## The licence server

| What | Why, and on what basis | How long |
|---|---|---|
| Your **invite code**, and your **email address** if you activate with one or ask for an invite | To give you a licence and recover it (our agreement with you) | Until you ask us to delete it, and no more than 24 months after your licence ends |
| A random **install id** made when Scaen first runs, a **device label** made of your Mac's chip and macOS version (never its name), the **app version** and **when it last checked in** | To tie the licence to your Mac, apply the limit on Macs and let you release one (our agreement; our legitimate interest in preventing sharing and abuse) | As long as the licence record |
| The **licence**: its group, dates and status | To say what your copy may do (our agreement) | As long as the licence record |
| **Counts of use** (exports, projects opened, agent sessions) | Only if you turn on Settings, Licence, "Share anonymous usage counts"; to improve the beta (your consent) | 180 days |
| **Crash reports** (the kind of failure, a short message and a technical trace with your folder names removed, the app version and install id) | Only if you turn on Settings, Licence, "Send crash reports"; to fix crashes (your consent) | 180 days |
| A **record of changes** to licences and settings | To run the service and sort out disputes (legitimate interest) | 180 days |

The server sees your IP address when your copy connects, as any server does. We do not store it with your licence; Cloudflare processes it to
deliver and protect the service. We never receive your footage, file names, project contents, prompts, transcripts or anything you type.
Turning a switch off stops further sending; to remove what was already sent, or your whole licence record, email us.

## AI-made sound and picture

When an export contains a voice or footage that an AI model made inside Scaen, the file carries a machine-readable label saying so (the
IPTC "digital source type"). It names no person. Platforms may show their own AI label when they see it.

## If you sign up, email us, or visit scaen.app

| What | Why, and on what basis | How long |
|---|---|---|
| **Beta sign-up** on scaen.app: your email address and what you choose to write about what you make, your agent and your Mac | To decide whom to invite and to send you an invite, at your request. It is stored on the licence server and emailed to us | Until you ask us to delete it, and no more than 12 months after you sign up |
| **Email** to hello@scaen.app: your address and what you write, including what you tell us when you ask for a beta invite | To reply, send invitations and fix what you report. Our basis is your request and our legitimate interest in answering you | Until the matter is done and no more than 24 months after your last message, or sooner if you ask |
| **Visits to scaen.app**: the website is served by Cloudflare, which processes your IP address and request details to deliver and protect it. The site sets no cookies and has no analytics or trackers | Our legitimate interest in running a safe website | As Cloudflare's own policy says; we keep no copy |
| **Downloads and bug reports** on GitHub | GitHub serves the files and hosts the public issue tracker under its own policy | Issues stay public until removed |

Our email is delivered through Cloudflare's email routing to our mail provider. Cloudflare (which also hosts the licence server), GitHub and the mail provider may process data
outside your country, including in the United States, under their own safeguards for such transfers. We do not sell personal data or use it
for advertising.

## YouTube

Scaen uses YouTube API Services. If you connect YouTube, you agree to the [YouTube Terms of Service](https://www.youtube.com/t/terms), and the [Google Privacy Policy](http://www.google.com/policies/privacy) covers what Google does with your data. Scaen's use and transfer of information received from Google APIs follows the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including its Limited Use requirements.

- **Posting** asks only for permission to upload videos and to read the name of the account you connect.
- **Channel statistics** is a separate choice. It adds read-only permission for your channel (the YouTube Data API and the YouTube Analytics API). Scaen reads your channel's name and public counts; your videos' titles, publish dates, lengths, visibility and counts; and YouTube's analytics for them, such as views, watch time, audience retention, subscribers gained and traffic sources. It does not read comment text, viewer identities or earnings.
- Neither permission lets Scaen change or delete anything already on your channel.
- **Where it is kept.** Only on your Mac, in Scaen's own folder, never in a project and never sent to us. It is used only to show it to you and, if you allow it, to your agent.
- **Your agent.** An agent can read these statistics only while you have switched on "Let my agent read these numbers". It is off until you do. What the agent reads goes to that agent's provider as part of your conversation, under that provider's terms.
- **Deletion.** "Delete stored statistics" removes the copy on your Mac at once. Disconnecting YouTube does the same and revokes Scaen's sign-in. If the sign-in stops working, the copy is deleted when Scaen finds out, and nothing older than 30 days is kept. None of this changes anything on YouTube.
- **Removing access.** Besides Disconnect in Settings, Connections, you can remove Scaen's access on [Google's security settings page](https://security.google.com/settings/security/permissions).
- We do not sell this data, use it for advertising, or combine it across channels. No person at Scaen can see it.

## Agents you connect

If you connect an AI assistant or other software to Scaen, it can read and edit the open project through Scaen's local connection. What that software does with the information is governed by
its own provider's policy, not ours.

## Children

Scaen is not directed at children under 16, and the project does not knowingly collect data from anyone.

## Your rights

To remove everything Scaen stored on your Mac, delete the app and the folder
`~/Library/Application Support/Scaen`. For anything we hold, such as your licence record or your emails, you can ask us to see, correct or delete it, to restrict or
object to our use of it, or to send it to you, by emailing [hello@scaen.app](mailto:hello@scaen.app). If you are in the EU, the UK or
another place with such a right, you can also complain to your data protection authority. If you open a public issue on GitHub, GitHub's policy applies to what you post there.

## Changes and contact

We will post changes here and update the date. Contact: email [hello@scaen.app](mailto:hello@scaen.app), or open an issue at https://github.com/Adityasamant011/scaen/issues.
