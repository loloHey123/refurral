<img src="images/icon.png" width="72" alt="">

# Refurral

Find who can refer you, while you browse jobs on LinkedIn.

Hover a company name and Refurral shows the people you already know there, its open roles, and what it's like to work there. Save the people you want to ask, and keep track of how it goes.

**[Download Refurral](https://github.com/loloHey123/refurral/releases/latest/download/refurral.zip)** · free, for Chrome and Brave on a computer

![A jobs page where companies are highlighted. Hovering one opens a card with connections, roles and company details, then a saved list with a drafted message.](images/demo.gif)

[Watch the full video](refurral-demo.mp4). The companies, people and numbers in it are made up, on a mock jobs page. The extension is the real one.

## Why

A referral is one of the best ways to get an application read. But LinkedIn makes you check company by company to find out who you know, and by then you've lost the job you were looking at. Refurral puts the answer on the job itself.

## What it does

| Who you know there | What it's like there |
| --- | --- |
| <img src="images/people.png" width="380" alt="The card listing four connections at a company, grouped by job"> | <img src="images/company.png" width="380" alt="The card showing employee reviews and pay for a company"> |
| **Your list of people to ask** | **A first draft of the message** |
| <img src="images/connects.png" width="380" alt="The saved list with a status for each person"> | <img src="images/draft.png" width="380" alt="A drafted referral message, ready to copy"> |

- **Highlights** companies on the page that are hiring for your job titles. Ones where you know someone look different from ones where you don't.
- **Shows your connections** at a company, with people in your field and recruiters first.
- **Lists open roles** there that match your job titles and locations.
- **Keeps a list** of people to ask, with a status and a note for each. Archive the ones you're done with, and restore them any time.
- **With a Claude API key (optional):** funding, a summary of employee reviews, pay, and a draft of your message. You always send it yourself.

There's also a cat.

## Install

It isn't in the Chrome Web Store, so there are a few extra steps. It takes about two minutes.

1. [Download refurral.zip](https://github.com/loloHey123/refurral/releases/latest/download/refurral.zip) and unzip it.
2. Move the `refurral` folder somewhere it can stay, like Documents. Your browser runs it from there, so don't delete or move it later.
3. Go to `chrome://extensions` (in Brave, `brave://extensions`).
4. Turn on **Developer mode**, at the top right.
5. Click **Load unpacked** and choose the `refurral` folder.
6. Click the puzzle piece in the toolbar and pin Refurral, so it's easy to find.
7. Refresh any LinkedIn tabs you have open.

## Set it up

Click the cat in your toolbar.

1. **Add your job titles** and where you want to work.
2. **Import your connections.** LinkedIn gives you the file:
   - Open [Download my data](https://www.linkedin.com/mypreferences/d/download-my-data) on LinkedIn.
   - Pick the first option, then **Request archive**.
   - LinkedIn emails you when it's ready, within a day.
   - Unzip it and drop `Connections.csv` into Refurral.
3. **Add a Claude API key,** if you want the extras. Skip it if you don't.

You don't have to wait for LinkedIn's email. Highlights and open roles work right away.

## Use it

1. Browse jobs on LinkedIn as usual. Companies hiring for your titles are highlighted.
2. Hover a company name to open its card.
3. Click the bookmark next to anyone you could ask.
4. Click the cat in your toolbar to see everyone you've saved.
5. Click a person to draft a message, add a note or open their profile. Change their status as things move: To ask, Messaged, Talking, Referred, Cancelled.

Come back and import a new file every month or so, so people you've just connected with show up.

## The Claude API key

Everything except funding, reviews, pay and message drafts works without one.

A key is separate from a Claude subscription. You [create one here](https://platform.claude.com/settings/keys), and Anthropic charges you for what you use. Funding looks itself up when you open a company's details; reviews and drafts only run when you ask. Refurral stops at $5 a month, and you can change that in Settings.

These answers are written by AI from web searches. Check the linked sources before you rely on them.

## Before you install

**LinkedIn doesn't allow extensions like this one.** Refurral isn't made or approved by LinkedIn, and [LinkedIn's rules](https://www.linkedin.com/help/linkedin/answer/a1341387) prohibit third-party extensions that read or change its pages. It could restrict your account for using one. Refurral never sends messages, connects with people or clicks anything for you, but the risk isn't zero, so decide for yourself.

**Your data stays with you.** There's no account, no tracking and no Refurral server. Your connections, saved people and notes stay in your browser. [Read exactly what goes where](PRIVACY.md).

**It's new.** I've tested it in Chrome and Brave on a Mac. Edge and other Chromium browsers should work, but I haven't tried them. It doesn't work in Safari, Firefox or on phones.

## Questions

**A timer appeared.** LinkedIn limits how many lookups anyone can make in a short time. Keep browsing, and Refurral picks up again when the timer ends.

**It says I don't know anyone, but I do.** Companies often go by more than one name. Click **Not seeing someone?** on the card and pick the name your connection uses. If you connected recently, import a newer file.

**Nothing happens when I hover.** Refresh the LinkedIn tab. If that doesn't help, check that Refurral is turned on in `chrome://extensions`.

**How do I update?** Download the new zip, replace the files inside your `refurral` folder, then click the reload arrow on Refurral in `chrome://extensions`. Keep the folder in the same place and your saved people stay.

**How do I back up my list?** Click **Export CSV** at the bottom of Connects.

**How do I remove it?** Click **Remove** in `chrome://extensions`. That deletes everything it saved too.

## Tell me what you think

Found a bug or have an idea? [Open an issue](https://github.com/loloHey123/refurral/issues). Issues are public, so leave out names and your API key.

This page has the download and the guide, not the source code. Open source packages it uses are listed in [the notices](THIRD-PARTY-NOTICES.txt).
