# Merging apps

Several entries in ShiftControl for one real product, such as "Acme Standard" and "Acme Premium", or one entry for each product in a suite. The goal is one app with licenses, the same users, the same spend, and no one who loses access by surprise.

## Should these be merged?

Merge when it is one vendor account, one admin console and usually one invoice.

Do not merge when:

- the entries are separate accounts or tenants, such as production and staging, or two regions
- users sign in to them separately and both sign-ons are in use
- different departments own and pay for them, and the admin wants that split

If you are not sure, ask. Leaving two entries apart costs little.

## Choose the app to keep

**Keep the entry that users sign in through.** Archiving an app deletes its sign-on. If the app is linked to a connected directory, archiving also deletes the app and its access group in that directory.

`get_app` does not show the link, so check it like this:

1. Call `list_directories`. If JumpCloud is not connected, no entry is linked.
2. If it is connected, call `list_app_users` for each entry. A warning that the app has no link to an app in the directory means that the entry is not linked. If there is no such warning, or the call fails, treat the entry as linked.

Show the admin what you found, and ask which entry users sign in through before you propose an archive.

| Situation | Keep |
|---|---|
| One entry is linked or has single sign-on | That one |
| None is linked | The one with the most users, or the clearest name |
| More than one is linked | **Stop and ask.** The admin must say which sign-on is live. Do not archive a linked entry until they have moved users to the other one and tested it. |

A new app is rarely needed. An existing entry already has its users, history and contract record.

## Order

Each step is its own numbered change. Do not start a step until the one before it is checked.

1. **Record the starting point.** For every entry: users, groups, any rule that gives access, annual estimate, contract dates and notes. Show the admin this table. It is also the only way back, because restoring an archived app does not restore its assignments.
2. **Draft the licenses** on the app you keep. The old entries usually are the options: "Acme Standard" and "Acme Premium" become Standard and Premium. Save without prices.
3. **Move the users.** Use `assign_to_app` to give the kept app the same groups and individuals as the old entries. Assign the group where the old entry used a group. Read the warning in that tool's description about groups in a connected directory. Say it to the admin before they approve.
   `assign_to_app` does not copy a **rule**. If `list_app_users` or `list_user_apps` shows that users have an old entry by rule, new users who match it would stop getting the app after the merge. Ask the admin to set up the same rule on the kept app in ShiftControl, or to confirm that it is no longer wanted.
4. **Record licenses.** Which old entry a user came from is good evidence of their plan. Check it against the vendor's list if you have one. **Old entries are often incomplete**, so users can hold products the entries never showed. When the two disagree, the vendor's list wins and spend can go up. Tell the admin that the bill did not change, only the record of it. A user in both the Standard and the Premium entry needs a question, not a guess.
5. **Move the contract details.** Copy the renewal date, billing frequency and currency that still apply to the kept app. If the old entries disagree, ask.
6. **Rename the kept app** if it still carries a plan name. `update_app` also writes to a connected directory. Read its description first.
7. **Add prices.** From now until step 9, spend counts both the kept app and the old entries. Tell the admin, and go straight on.
8. **Check before you archive.** All of these must be true:
   - everyone in an old entry is in the kept app, or the admin said they should not be
   - every rule on an old entry also exists on the kept app, or the admin said to drop it. If you cannot tell, stop and ask
   - everyone has a license recorded, or the admin accepted the gap
   - the kept app's annual estimate equals the starting total of all the entries from step 1, including the app you kept, or you can explain the difference
   - no old entry holds a sign-on that is still in use
   - no old entry has an open request. Check with `list_work_items`
   - if employees can request an old entry, they can also request the kept app. Compare `requestable` in `get_app`. If the kept app is off, propose `update_app` with `requestable: true` as its own numbered change. For an app linked to a connected directory, that call also removes any group that was added to the app directly in that directory's console. Say so before the admin approves
9. **Archive the old entries.** Ask for this approval on its own. Name each entry and say what goes with it:

```
Archive the old entry. The new setup is checked and complete.

9. Archive "Acme Premium" (6 users)
   - All 6 users are already in "Acme", which was "Acme Standard"
   - Removes their assignments to the old entry, and any sign-on that entry has
   - Removes the old entry's shortcut from the employee portal. Users open everything from "Acme"
   - Keeps the cost and contract history
   - You can restore an entry later, but it comes back with no users in it

Reply "approve 9" to archive it, or leave it for now.
```

10. **Check again.** Read the archived list, the kept app and its users. Compare total spend with the starting point.
11. **Think about new users.** If users get the kept app through a group, a new member gets the app with no license recorded. Offer a group default for what everyone in that group holds. Read the notes on group defaults in the main skill first.

If the admin stops before step 9, say plainly that both sets of entries still count toward spend. Offer to remove the prices from the kept app until they are ready.

Archive. Never delete. `delete_app` also removes the cost and contract record.
