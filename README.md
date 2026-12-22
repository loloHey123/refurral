<img src="images/icon.png" width="72" alt="">

# Refurral

Refurral is a browser extension that shows who you know at a company while you're looking at its jobs on LinkedIn.

Hover over a company's name to see your connections there, its open roles and what employees say about it. You can bookmark the people you want to ask for a referral and keep track of who you've messaged.

**[Download Refurral](https://github.com/loloHey123/refurral/releases/latest/download/refurral.zip)** · free, for Chrome and Brave on a computer

![A jobs page where companies are highlighted. Hovering one opens a card with connections, roles and company details, then a saved list with a drafted message.](images/demo.gif)

[Watch the full video](refurral-demo.mp4). I made up the people, the companies and the jobs page in it. The extension is real.

## Why I made this

Finding a referral usually means leaving the job post, searching the company, and scrolling through your connections to see who works there. Then you do it again for the next company. I wanted all of that in one place.

## What it does

| Who you know there | What it's like there |
| --- | --- |
| <img src="images/people.png" width="380" alt="The card listing four connections at a company, grouped by job"> | <img src="images/company.png" width="380" alt="The card showing employee reviews and pay for a company"> |
| **Your list of people to ask** | **A first draft of the message** |
| <img src="images/connects.png" width="380" alt="The saved list with a status for each person"> | <img src="images/draft.png" width="380" alt="A drafted referral message, ready to copy"> |

- Highlights the companies on a page that are hiring for your job titles. If you know someone there, the highlight is solid. If you don't, it's a dotted underline.
- Shows your connections at a company, with recruiters and people in your field first.
- Lists the company's open roles that match your job titles and locations.
- Saves the people you want to ask, with a status and a note for each. You can archive people and bring them back later.
- If you add a Claude API key, it also looks up funding, pay and employee reviews, and drafts your message. It never sends anything, so you'll copy the message into LinkedIn yourself.

A small pixel cat appears during setup and when you update someone's status.

## Install

Refurral isn't in the Chrome Web Store, so you'll install it by hand. It takes about two minutes.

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
3. **Add a Claude API key** if you want reviews, pay and message drafts. This step is optional.

Highlights and open roles already work while you wait for LinkedIn's email.

## Use it

1. Browse jobs on LinkedIn as usual. Companies hiring for your titles are highlighted.
2. Hover over a company name to open its card.
3. Click the bookmark next to anyone you could ask.
4. Click the cat in your toolbar to see everyone you've saved.
5. Click a person to draft a message, add a note or open their profile. You can also change their status to To ask, Messaged, Talking, Referred or Cancelled.

Import a new file every month or so to pick up people you've connected with since.

## The Claude API key

You only need a key for funding, reviews, pay and message drafts.

It's separate from a Claude subscription. You can [create one here](https://platform.claude.com/settings/keys), and Anthropic charges you for what you use. Refurral looks up funding when you open a company's details. Reviews and drafts only run when you click for them. It stops spending at $5 a month, which you can change in Settings.

Claude writes these answers from web searches and can get things wrong, so check the linked sources.

## Before you install

**LinkedIn doesn't allow extensions like this one.** Refurral isn't made or approved by LinkedIn, and [LinkedIn's rules](https://www.linkedin.com/help/linkedin/answer/a1341387) prohibit third-party extensions that read or change its pages. It could restrict your account for using one. Refurral never sends messages, connects with people or clicks anything for you, but there's still some risk.

**Your data.** Your connections, saved people and notes are stored in your browser. I don't have a server, so I can't see any of it. Refurral does look things up on LinkedIn and a few other sites, and the [privacy page](PRIVACY.md) lists what it sends.

**Browsers.** I've tested it in Chrome and Brave on a Mac. Edge and other Chromium browsers should work, but I haven't tried them. It doesn't work in Safari, Firefox or on phones.

## Questions

**A timer appeared.** LinkedIn limits how many lookups anyone can make in a short time. Keep browsing, and Refurral picks up again when the timer ends.

**It says I don't know anyone, but I do.** Companies often go by more than one name. Click **Not seeing someone?** on the card and pick the name your connection uses. If you connected recently, import a newer file.

**Nothing happens when I hover.** Refresh the LinkedIn tab. If that doesn't help, check that Refurral is turned on in `chrome://extensions`.

**How do I update?** Download the new zip, replace the files inside your `refurral` folder, then click the reload arrow on Refurral in `chrome://extensions`. Keep the folder in the same place so you don't lose your saved people.

**How do I back up my list?** Click **Export CSV** at the bottom of Connects.

**How do I remove it?** Click **Remove** in `chrome://extensions`. That deletes everything it saved too.

## Tell me what you think

If you find a bug or have an idea, [open an issue](https://github.com/loloHey123/refurral/issues). Issues are public, so please leave out people's names and your API key.

This page has the download and the guide, not the source code. Open source packages it uses are listed in [the notices](THIRD-PARTY-NOTICES.txt).
