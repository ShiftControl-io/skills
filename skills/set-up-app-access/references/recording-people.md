# Recording people

How to go from a vendor's member list to correct records in ShiftControl.

## Match

Compare the vendor's list with `list_app_users`.

1. **Work email, ignoring case.** This is a match.
2. **Another address of the same person.** Use `get_user`, which lists aliases and other addresses. Show the match to the user: "Vendor has `s.lee@example.com`, ShiftControl has `sam.lee@example.com`."
3. **Same name, different email.** Not a match. Ask.
4. **Shared or service accounts**, such as `billing@example.com`. List them separately. They often hold a paid seat, and often an admin role.

An admin account that exists only at the vendor, such as a break-glass or setup account, cannot be recorded in ShiftControl. Tell the user, and offer to name it in the app's notes.

`list_app_users` can return warnings and unmatched people. Read both before you trust the list, and pass them on.

## The four groups

| In the vendor's list | In ShiftControl | What to do |
|---|---|---|
| Yes | Yes | Propose their license and role |
| Yes | No | Report it. Either they need the app in ShiftControl, or the seat should be removed at the vendor. The user decides. |
| No | Yes | Report it. They may never have signed in, or may have been removed at the vendor. Leave them "Not set". |
| Unclear | Unclear | Ask |

Point out anyone who is suspended in the directory and still holds a paid seat or an admin role. That is usually the most useful line in the report.

## Record

`record_app_access_holdings` sets the **complete** individual record for each person in the call. It is not a patch.

- **Every person in one call gets the same selection.** Use one call for each distinct combination.
- **Include what they already hold.** If someone has a recorded role and you send only a license, the role is removed. Read `list_app_access_holdings` first and send both.
- **Check the first person in each group with `evaluate_app_access`** before you write. It changes nothing and shows errors. **The preview fills in the default for a required choice you left out. Recording does not.** If the preview shows a license you did not send, that is the default, not a fact about the person. Do not copy it into the record.
- **Unknown license, known role:** record the role and leave the license out. It shows as "Not set", which is true.
- **Records from a group stay.** This call replaces individual records only. If a person's license comes from a group default, do not record it again.

Record people who already hold the access. If someone should have a different license from the one they hold, record what they hold **today**, then offer the change as a request.

### Check a long list

`list_app_access_holdings` returns people in pages. While `has_more` is true, call it again with `page` set to `next_page` and the same `pageSize`. Read every page, then compare every person with the approved list. Do not report success from part of the list. Use a `pageSize` of 25 when people hold several products or the app has a group default, because each person takes more room. If a page is still too long to read, start again from page 0 with a smaller one.

The "Not set" counts cover the whole app on every page. Do not add them together.

## When there is no list

Some vendors have no export and no connector. Ask for the exceptions, not for every person:

> Eight users have Acme Docs. Who are the admins, and is anyone on a plan other than Plus?

Then show the full list with every name filled in, marked "from you", and get approval. An answer of "everyone else is on Plus" is evidence. A blank is not.
