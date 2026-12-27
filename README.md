# Standvue

**Your Jira and Confluence in one window.** A free Windows dashboard for Scrum Masters and Project Managers.

### [⬇ Download Standvue for Windows](https://github.com/alkouras/standvue/releases/latest/download/Standvue-Windows.zip)

Unzip it and double-click `Standvue.exe`. There is nothing to install and you don't need admin rights. If you'd like a Start menu entry, use the [installer](https://github.com/alkouras/standvue/releases/latest/download/Standvue-Setup.exe) instead.

![Standvue's daily view, with made-up demo tickets](images/standvue-light.jpg)

## What it answers

| | |
|---|---|
| **Before Stand-up** | What changed since the last working day? |
| **Daily Work** | Who is working on what, who is overloaded, who owes me an answer, what is ready to ship? |
| **Team Reports** | How did the sprint go? Velocity, cycle time, QA rework, retro prep, all downloadable as Word documents |
| **Risk Assessment** | What needs a decision, is the sprint goal at risk, where is work stuck, what could delay the release? |
| **My Section** | The tickets and Confluence pages you want to keep an eye on |
| **Release notes** | A first draft from the tickets you pick, saved as Word or published to Confluence |

![Team Reports in Standvue](images/standvue-reports.jpg)

![Standvue in dark mode](images/standvue-dark.jpg)

*All screenshots show Standvue's made-up demo data.*

## Is it safe?

- **It only reads your Jira.** Standvue never creates, changes or deletes a ticket. The one thing it can write is a release notes page in Confluence, and only after you press **Publish now**.
- **Your data stays with you.** Standvue talks straight from your PC to Atlassian. There is no Standvue server, no tracking and no account to create.
- **Your sign-in** is kept in Windows Credential Manager, never in a file.

## Get started

1. **Download** the ZIP, unzip it and open `Standvue.exe`.
2. **If Windows says "Windows protected your PC"**, choose **More info → Run anyway**. Windows shows this because Standvue isn't code-signed yet. To check your download, compare it with `SHA256SUMS.txt` on the [release page](https://github.com/alkouras/standvue/releases/latest).
3. **Press Sign in** and enter your Jira site, your email and an Atlassian API token. **How do I get an API token?** shows you how; it takes about a minute.
4. **Open Customize** and add your first Jira space. **Read from my Jira** fills in your statuses, sprints and people. Check them and press **Save**.

Just want a look? Turn on **Demo data** in **Customize → Local cache**. It needs no sign-in.

## What you need

- Windows 10 or 11, 64-bit. Windows 11 has everything Standvue needs. On Windows 10 you may need Microsoft's free [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/); the installer adds it for you.
- Jira **Cloud** (a site like `yourname.atlassian.net`). Jira Server and Data Center aren't supported.
- A company can switch off API tokens. If Atlassian refuses yours, ask your Atlassian admin.

Standvue works best for teams using Scrum. Kanban teams can use it too; the sprint reports then cover fixed periods of 1 to 4 weeks.

## Help and feedback

The full guide is in the ZIP as a PDF, and inside Standvue under **Guide**.

Found a problem or missing something? [Open an issue](https://github.com/alkouras/standvue/issues). Please leave out company data, ticket texts and API tokens.

## Support Standvue

Standvue is free, and I make it in my spare time. If it saved you a little of yours, you can [☕ buy me a coffee](https://paypal.me/alkissavva). It opens PayPal, and you choose the amount.

## Licence

Standvue is free to use, at home and at work, and you may share unchanged copies. See [LICENSE.txt](LICENSE.txt). The source code isn't published.

Standvue is an independent app. It is not made, endorsed or supported by Atlassian. Atlassian, Jira and Confluence are trademarks of Atlassian.
