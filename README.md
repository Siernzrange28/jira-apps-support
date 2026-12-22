# Support and privacy

For six Jira apps built for Codegeist 2026: Empty Shelf, Where's My Ticket, Pileup, Now Serving, They Keep Asking and Won't Scan. Pileup used to be called One Reply, and Now Serving used to be called Waiting On Me.

## Support

Open an issue here. Say which app, what you pressed and what you saw. Issues are public, so leave out names and customer details.

<a id="privacy-for-all-four"></a>

## Privacy

- Everything runs on Atlassian Forge. Nothing is sent to servers outside Atlassian.
- They Keep Asking also uses AI. What the customer asked for, the names on that project's list and the last few ways people asked for each one go to Claude through Atlassian's own Forge LLM service. The other five use plain rules.
- No analytics and no ads. Nothing is sold or shared.
- The apps read your Jira so they can show you the page. Only what's listed below is saved, in Atlassian's own Forge storage, separately for each Jira site.
- Comments, status changes and tickets the apps make are normal Jira activity. They stay in your Jira and follow its permissions.
- If you ask a Rovo agent something, Rovo handles that chat under Atlassian's terms. The app gets the question it needs and works out the answer. It doesn't save the chat.
- The apps also save markers that stop the same thing from being sent twice. Those hold ticket keys and codes, not words from your tickets. Most expire on their own, Now Serving's after 7 days.
- To have what an app saved about your account removed, open an issue and say which app. Leave names and account IDs out of the post, because it's public.
- Uninstalling an app ends its access. Saved data is then handled under Atlassian's Forge storage rules.

## What each app saves

**Empty Shelf**
- the bins: name, length or item, how many the system says are there, and the price
- which bins are marked empty, and the Jira ticket that goes with each count
- the last 16 events: which bin, when, the language and the result
- no names, email addresses or Atlassian account IDs

**Where's My Ticket**
- the desk's choices about what customers see
- when a reminder was sent on a request and the account ID of the person who sent it
- how long past requests of each kind took, for up to a day. No names, just the times.

**Pileup**
- each reply you send, up to 200 in a project: the words, the name of the pile (the summary of one of its tickets), the ticket keys, and what happened on each ticket
- the account ID of the person who sent it, so they can take it back. No names.
- which tickets you put together or keep apart by hand

**Now Serving**
- for each person who uses it, by account ID: what they hid or moved to tomorrow, how many things they cleared per day for the last 14 days, and what's needed for Undo, for 7 days. For a reply, that includes the words of the reply.
- the ticket keys those belong to, but not the words in the tickets

**They Keep Asking**
- each ask: the words somebody typed, when, which of the three buttons, what the customer did, and the account ID of the person who logged it. The app's own screens don't show who logged what. In Jira, the first person is the ticket's reporter and the others who logged it are watchers.
- each item: its name, the price if somebody typed one, the answer, and its ticket key
- how many times the AI ran that day

**Won't Scan**
- each box: the company, what was wrong, how many, when, and the account ID of the person who logged it. The app's screens don't show who logged what. The next time somebody opens the page, anything older than about ten minutes becomes a daily total with no account ID.
- each company: its name, when somebody told them, and its Jira ticket keys
- how many minutes one label takes to fix, if you change it
- if you add a photo, the full one goes on the Jira ticket and the app keeps a small copy to show on its own page

## The try-it website

The apps at https://jira-apps-88691130749.us-central1.run.app run in your own browser with made-up data. That site sets no cookies and has no analytics. It runs on Google Cloud, which keeps ordinary server logs.

## Pretend data

The apps can show made-up tickets, people, stock and prices so you can try them on an empty site. That part stays in your browser, except in Empty Shelf, where the demo shelf is saved like a real one and its count tickets are real Jira tickets.
