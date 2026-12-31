# What Google permissions allow

Google calls a permission a "scope". `list_my_oauth_apps` returns them as addresses, such as `https://www.googleapis.com/auth/gmail.readonly`. This page shows the last part.

The three levels are this skill's own, to help someone decide what to look at first. They are not Google's. Google has its own classes, "sensitive" and "restricted", for some permissions. The last column says "yes" where a permission is on [Google's restricted list](https://support.google.com/cloud/answer/13464325), which means wide access to a user's data. The list was checked in December 2026 and can change.

An app's level is its strongest permission.

## Broad

| Permission | In plain words | Google: restricted |
|---|---|---|
| `https://mail.google.com/` | Read, write, send and permanently delete all your email | yes |
| `gmail.modify` | Read, write and send your email | yes |
| `gmail.readonly` | Read all your email and settings | yes |
| `gmail.compose` | Manage drafts and send email | yes |
| `gmail.send` | Send email as you | |
| `gmail.insert` | Add email to your mailbox | yes |
| `gmail.settings.basic`, `gmail.settings.sharing` | Change your mail settings and filters. A filter can forward or hide mail. | yes |
| `drive` | See, change and delete all your Drive files | yes |
| `drive.readonly` | See and download all your Drive files | yes |
| `chat.messages`, `chat.messages.readonly`, `chat.readonly` | Read your Google Chat messages. Without `readonly`, also send and change them. | yes |
| `documents`, `spreadsheets`, `presentations`, `forms.body` | See, change and delete **all** your Docs, Sheets, Slides or Forms | |
| `cloud-platform` | See, change and delete your Google Cloud data | |
| Anything starting with `admin.` | Reach company-wide administration. For example, `admin.directory.user.readonly` sees information about every user in your company. | |
| `https://www.google.com/accounts/OAuthLogin` | Not in Google's public list. Google Chrome and Google's own device sign-in use it. Tell IT if any other app has it. | |

## Some

| Permission | In plain words | Google: restricted |
|---|---|---|
| `calendar` | See, change, share and permanently delete all your calendars | |
| `calendar.events` | See and change events on all your calendars | |
| `calendar.events.owned` | See and change events on calendars you own | |
| `calendar.readonly`, `calendar.events.readonly` | See your calendars or events | |
| `calendar.calendarlist.readonly`, `calendar.settings.readonly` | See your list of calendars or your calendar settings | |
| `contacts` | See, change and delete your contacts | |
| `carddav` | Not in Google's public list. Phones and computers use it to sync contacts. | |
| `contacts.readonly`, `contacts.other.readonly`, `directory.readonly` | See and download your contacts, the contacts Google saved for you, or your company's directory | |
| `gmail.metadata` | See who you email and the subject lines, but not the text | yes |
| `gmail.labels` | See and change your mail labels | |
| `drive.meet.readonly` | See Drive files made by Google Meet, such as recordings | yes |
| `drive.scripts` | Change how your Google Apps Script scripts behave | yes |
| `drive.metadata`, `drive.metadata.readonly` | See file names and details, but not what is in them | yes |
| `drive.activity`, `drive.activity.readonly` | See what happened to your files | yes |
| `tasks` | See, change and delete your tasks | |
| `drive.file` | See and change **only** the files you open or create with this app. This is the careful choice for an app that works with files. | |

## Sign-in only

| Permission | In plain words |
|---|---|
| `openid`, `email`, `profile`, `userinfo.email`, `userinfo.profile` | Know who you are: your name, email address and picture |

## Reading combinations

- **`readonly` still means everything can be read and copied.** An app that can read a mailbox can also read password reset emails.
- **Calendar entries hold more than times.** They often have meeting links, attendees, attachments and notes.
- **Broad file access next to `drive.file`** means the broad one applies.

## Not on this page

Look it up in [Google's list of scopes](https://developers.google.com/identity/protocols/oauth2/scopes). Google keeps separate pages for [Gmail](https://developers.google.com/workspace/gmail/api/auth/scopes), [Drive](https://developers.google.com/workspace/drive/api/guides/api-specific-auth) and [Calendar](https://developers.google.com/workspace/calendar/api/auth). If you cannot find it, say that you are not sure what it allows.
