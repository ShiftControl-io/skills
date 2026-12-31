# Structure patterns

How to turn what a vendor sells into licenses and roles in ShiftControl. This works for any app. Vendors named here are **examples only**: never choose a layout because you recognize the vendor. Choose it from this customer's evidence, and confirm their current plans, roles and prices.

## Choose the layout first

Answer these four questions from the evidence you gathered, for any app:

| Question | Yes | No |
|---|---|---|
| 1. Does the bill change when one more user gets a license? | Set up licenses. Go to 2. | No License choice. Go to 4. (Patterns 2 and 5) |
| 2. Can one user hold more than one paid item at the same time? | Go to 3. | One License choice, `SINGLE`. (Pattern 1) |
| 3. Can two users at this customer be on different plans of the **same** product? | That product gets its own choice. (Patterns 3 and 4) | All such products share one Products choice, `MULTIPLE`. (Pattern 3) |
| 4. Can one user hold more than one role at the same time? | Role choice is `MULTIPLE`. | Role choice is `SINGLE`. |

**What the vendor sells is not the answer.** A pricing page that lists Standard and Premium does not mean this customer has both. Question 3 is about the plans this customer pays for.

**If the evidence does not answer a question, ask the admin** before you draft, in their words. For question 3: "Are all your users on the same plan of each product, or are some on a different plan?" If the admin does not know, draft the simpler layout, with fewer choices, and say in the draft that you assumed it.

**Give the reason in the draft**, in one line, so the admin can correct the layout and not only the names and prices.

If no pattern below fits, follow the answers to the four questions, not the nearest pattern.

## The settings

| Setting | Use it like this |
|---|---|
| `kind` | `LICENSE` for something paid for, `ROLE` for permissions, `OTHER` for a choice that is neither, such as a region. Only `LICENSE` options can have a price. |
| `cardinality` | `SINGLE` when a user holds one. `MULTIPLE` when a user can hold several at once, such as several scoped admin roles. |
| `is_ranked` | `true` when the options go from less to more. Needs `SINGLE`. |
| `sort_order` on an option | In a ranked choice, the lowest number is the **least** access. The web app shows the highest first. |
| `is_required` | `true` when everyone with the app must have one. |
| `default_option_id` | The option used when a required choice is left out of a request or a group default. Use the least access, never an admin role. Recording a user never uses it, so an unknown license stays "Not set". |
| `is_requestable` | `false` for options employees should not ask for. |
| `is_dynamic` | `false`, unless you are sending back an existing item that has it on. |
| `downgrades_skip_approval` | Keep the current value. Change it only if the admin asks. |

Names must be unique among active choices, and among the options in one choice.

## Pattern 1: one plan per user, a few roles

Most collaboration and AI tools.

```
License   SINGLE, ranked, required     Standard < Premium
Role      SINGLE, ranked, required     Member < Admin < Owner
```

## Pattern 2: one plan for the whole company, roles matter

The company pays one fee, and what you want to know is who can do what. Many infrastructure and security tools work this way.

```
Role      MULTIPLE, not ranked, required   one option for each vendor role you track
```

Do not create a License choice. The cost stays on the app as a fixed cost. Use `SINGLE` and ranked instead if the vendor allows only one role for each user.

**Include the ordinary role**, such as "Member", when most users are not admins. Make the choice required and this role its default, and still record it for each user who holds it. Without it, everyone who is not an admin shows as "Not set", which looks the same as "we do not know". A user can hold it together with an admin role.

A vendor can offer dozens of roles. Start with the roles users actually hold, plus every role that can manage members, billing or security. Offer to add the rest.

## Pattern 3: a suite of separate products

One vendor, several products, and each user has some of them.

```
Products   LICENSE, MULTIPLE, not ranked, optional   Product A, Product B, Product C, ...
Role       ROLE, SINGLE, ranked, required            User < Product admin < Organization admin
```

**Use one Products choice when each product has one plan for the whole company.** A user holds each product they use, and their cost is the sum. Name the options after the products, not the plans. Do not add a "None" option: a user who holds nothing shows as "Not set".

For example, a company with Jira and Confluence, each on one plan, has the options "Jira" and "Confluence".

Include every product that is billed per user, such as a sign-on or security add-on that covers everyone. Its invoice can be separate, so ask.

**Give a product its own choice only when users here are on different plans of it**, such as some on Standard and some on Premium. Products with one plan stay together in the Products choice:

```
Product A   LICENSE, SINGLE, ranked                  None < Standard < Premium
Products    LICENSE, MULTIPLE, not ranked, optional   Product B, Product C
```

Here the price of "None" is `0`.

## Pattern 4: a base subscription with a paid extra

Everyone has the base, and some users have an extra. For example, a company might pay for Microsoft 365 and buy the Office desktop apps separately for some users.

```
License            LICENSE, SINGLE, ranked     one option for each base plan in use
Extra              LICENSE, SINGLE, ranked     None < Included in plan < Add-on
```

If the vendor sells a single plan that already includes the extra, use one License choice and name the plans as the vendor does. Two choices are right only when the invoice shows two lines.

## Pattern 5: the vendor bills by device, usage or contract size

ShiftControl adds up prices **per user**. Do not turn a device count or a usage bill into a price per user. Leave the cost on the app as a fixed cost, track roles if they matter, and put the real billing basis in the notes.

## Prices

- Use what the customer pays, before tax, after any discount.
- Convert to the app's billing period. $10 a month on an app billed yearly is `120.00`.
- When two users on one plan pay different prices, for example an old contract price, ask the admin. Two options such as "Plus" and "Plus (2024 price)" keep the total right. One average price keeps the list short.
- A paid seat nobody holds is not in the total. Report it. Never raise the price of the other seats to make the total match.
- Company-wide fees go in the app's platform fee, which ShiftControl adds once. Do not spread them across users.

## Changing an existing setup

- Send every existing choice, option and rule back with its ID. An item you leave out is **archived**.
- To rename an option, keep its ID and change its name. A new option with the new name leaves users on the old one.
- Before you archive an option, check `list_app_access_holdings` for users who hold it. Name them in the proposal, and record their new option first.
- If the app is in Advanced mode, or has rules, do not switch it to Simple. Keep the mode, the rules, and the parent and show-when settings as they are.
