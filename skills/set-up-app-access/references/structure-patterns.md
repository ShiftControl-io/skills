# Structure patterns

How to turn what a vendor sells into licenses and roles in ShiftControl. The product names here are examples of a **shape**. Always confirm the current plans, roles and prices for this customer. Do not copy them from this page.

## The settings

| Setting | Use it like this |
|---|---|
| `kind` | `LICENSE` for something paid for, `ROLE` for permissions, `OTHER` for a choice that is neither, such as a region. Only `LICENSE` options can have a price. |
| `cardinality` | `SINGLE` when a person holds one. `MULTIPLE` when a person can hold several at once, such as several scoped admin roles. |
| `is_ranked` | `true` when the options go from less to more. Needs `SINGLE`. |
| `sort_order` on an option | In a ranked choice, the lowest number is the **least** access. The web app shows the highest first. |
| `is_required` | `true` when everyone with the app must have one. |
| `default_option_id` | The option used when a required choice is left out of a request or a group default. Use the least access, never an admin role. Recording a person never uses it, so an unknown license stays "Not set". |
| `is_requestable` | `false` for options employees should not ask for. |
| `is_dynamic` | `false`, unless you are sending back an existing item that has it on. |
| `downgrades_skip_approval` | Keep the current value. Change it only if the user asks. |

Names must be unique among active choices, and among the options in one choice.

## Pattern 1: one plan per person, a few roles

Most collaboration and AI tools.

```
License   SINGLE, ranked, required     Standard < Premium
Role      SINGLE, ranked, required     Member < Admin < Owner
```

## Pattern 2: one plan for the whole company, roles matter

The company pays one fee, and what you want to know is who can do what. Many infrastructure and security tools work this way.

```
Role      MULTIPLE, not ranked         one option for each vendor role you track
```

Do not create a License choice. The cost stays on the app as a fixed cost. Use `SINGLE` and ranked instead if the vendor allows only one role for each person.

**Include the ordinary role**, such as "Member", when most people are not admins. Make it the default. Without it, everyone who is not an admin shows as "Not set", which looks the same as "we do not know". An admin can hold it together with an admin role.

A vendor can offer dozens of roles. Start with the roles people actually hold, plus every role that can manage members, billing or security. Offer to add the rest.

## Pattern 3: a suite of separate products

One vendor, several products, and each person has some of them. Atlassian is the usual example, with Jira, Confluence and Jira Service Management.

```
Products   LICENSE, MULTIPLE, not ranked, optional   Confluence, Jira, Jira Service Management, ...
Role       ROLE, SINGLE, ranked, required            User < Product admin < Organization admin
```

**Use one Products choice when each product has one plan for the whole company.** A person holds each product they use, and their cost is the sum. Name the options after the products, not the plans. Do not add a "None" option: a person who holds nothing shows as "Not set".

Include every product that is billed per person, such as a sign-on or security add-on that covers everyone. Its invoice can be separate, so ask.

**Use one choice for each product only when people are on different plans of the same product**, such as some on Standard and some on Premium:

```
Product A   LICENSE, SINGLE, ranked   None < Standard < Premium
Product B   LICENSE, SINGLE, ranked   None < Standard
```

Here the price of "None" is `0`.

## Pattern 4: a base subscription with a paid extra

Everyone has the base, and some people have an extra. Microsoft 365 with the Office desktop apps is one example.

```
License            LICENSE, SINGLE, ranked     one option for each base plan in use
Office apps        LICENSE, SINGLE, ranked     None < Included in plan < Add-on
```

If the vendor sells a single plan that already includes the extra, use one License choice and name the plans as the vendor does. Two choices are right only when the invoice shows two lines.

## Pattern 5: the vendor bills by device, usage or contract size

ShiftControl adds up prices **per person**. Do not turn a device count or a usage bill into a price per person. Leave the cost on the app as a fixed cost, track roles if they matter, and put the real billing basis in the notes.

## Prices

- Use what the customer pays, before tax, after any discount.
- Convert to the app's billing period. $10 a month on an app billed yearly is `120.00`.
- When two people on one plan pay different prices, for example an old contract price, ask the user. Two options such as "Plus" and "Plus (2024 price)" keep the total right. One average price keeps the list short.
- A paid seat nobody holds is not in the total. Report it. Never raise the price of the other seats to make the total match.
- Company-wide fees go in the app's platform fee, which ShiftControl adds once. Do not spread them across people.

## Changing an existing setup

- Send every existing choice, option and rule back with its ID. An item you leave out is **archived**.
- To rename an option, keep its ID and change its name. A new option with the new name leaves people on the old one.
- Before you archive an option, check `list_app_access_holdings` for people who hold it. Name them in the proposal, and record their new option first.
- If the app is in Advanced mode, or has rules, do not switch it to Simple. Keep the mode, the rules, and the parent and show-when settings as they are.
