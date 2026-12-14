# make.com sign up: 5 Form Fields, the 12-Character Password Rule, and How to Choose Between EU and US Hosting (Free Plan Included)

Signing up for Make takes about three minutes, costs nothing, and asks for five fields. New accounts land on the Free plan with **1,000 credits a month**, two active scenarios, and scenarios that can run no more often than every 15 minutes.

Three things trip people up, and none of them is the email address. The password has four rules that must all be satisfied at once. Hosting Region is a required EU-or-US choice you make before the account exists. The verification email sometimes takes a few minutes and sometimes lands in spam.

Below: the full plan lineup with current prices, the two decisions worth settling before you touch the form, the registration steps in order, and what to do when a step refuses to cooperate.

> **Quick answer:** the email form collects your work email, full name, password, hosting region and country, and submitting it costs nothing. Start on Free, build one scenario, and only pay once a schedule or a credit ceiling actually gets in your way. 👉 [Create a free Make account and pick your hosting region](https://www.make.com/en/register?pc=mation)

## Make's plans and prices

Make's pricing page currently shows five plans. The figures below are the US list prices displayed in November 2026, at the entry credit tier of 10,000 on paid plans. Price rises if you select a larger credit bundle, so the number you see at checkout depends on the tier you pick.

| Plan | Credits per month | Price (yearly billing / monthly billing) | What you get over the plan below | Sign up |
| --- | --- | --- | --- | --- |
| **Free** | 1,000 | $0 | Visual scenario builder, 3,500+ apps, routers and filters, 2 active scenarios, runs no more often than every 15 minutes | [Start on Free](https://www.make.com/en/register?pc=mation) |
| **Core** | 10,000 | $12 / $16 | Unlimited active scenarios, schedules down to every minute, Make API access, 100 MB files | [Sign up for Core](https://www.make.com/en/register?pc=mation) |
| **Pro** | 10,000 | $21 / $28 | Priority execution, custom variables, full-text search of execution logs, yearly credits pooled across 12 months | [Sign up for Pro](https://www.make.com/en/register?pc=mation) |
| **Teams** | 10,000 | $38 / $51 | Team roles, shared scenario templates | [Sign up for Teams](https://www.make.com/en/register?pc=mation) |
| **Enterprise** | Custom | Quote from sales | Custom functions, enterprise apps, SSO, audit logs, overage protection, 24/7 support | [Request Enterprise](https://www.make.com/en/register?pc=mation) |

Make displays different prices by country, so treat the table rendered for your own region as the one that applies. Everyone registers through the same form regardless of which plan they intend to buy, which is convenient: you can create the account free and choose a paid tier afterwards if you need one.

## Two decisions to make before you touch the form

Both are required fields on the sign-up page, and one of them is awkward to revisit later, so settle them first.

### Hosting Region: EU or US, and nothing else

The field renders two radio buttons, EU and US. There is no third option and no "decide later" checkbox.

Pick **EU** if the bulk of the data you plan to move through your scenarios sits in Europe, or if a client contract or internal policy requires EU data residency. Pick **US** otherwise, including when the SaaS tools you'll connect are primarily US-hosted.

Make's sign-up page does not state whether the hosting region can be changed once the account exists. Treat it as a one-time decision rather than a setting you'll adjust later, and ask support before committing if you're unsure which side of the line your data falls on.

### Which email address to use

The first field is labelled **Work Email**. Nothing on the page says a personal address gets rejected, and plenty of people register with Gmail. Use an address you'll still control in a year, because verification links, scenario error alerts and billing receipts all go there.

If you expect to add colleagues later, register with the company domain. Moving an existing workspace to a different login is avoidable work.

## The make.com sign up form, field by field

The official form contains five visible fields, in this order.

1. **Work Email.** Your login identity and the address the verification message goes to.
2. **Full Name.** Your name as it should appear inside the workspace.
3. **Password.** Four rules, enforced simultaneously, with the exact wording from the page:
   - Your password must contain at least 12 characters.
   - Your password must contain both upper-case and lower-case letters.
   - Your password must contain at least one numeric digit.
   - Your password must contain at least one special character, such as @, #, $.

   The 12-character minimum is the one people miss; a three-word phrase plus a capital letter, a digit and a symbol satisfies all four rules and is easier to retype from memory than a random string.
4. **Hosting Region.** EU or US, as covered above.
5. **Country.** A long alphabetical dropdown running from Turkey and Åland Islands through to Zambia, with China, Hong Kong, Taiwan, India, Singapore and the rest in between. Required, no default.

Then submit with the button labelled **Sign up for FREE**. Just below it sits the consent line: "By creating your account, you agree to the Terms of Service and Privacy Notice." A reCAPTCHA runs behind the form, which becomes relevant in the troubleshooting section.

The page also has an "or" divider above the form, offering a third-party account as an alternative route in. That path skips the field list above, so if you specifically want to control hosting region and country, use the email form.

## The verification email

Make sends a link to the address you registered with. Open it in the same browser and the account activates.

If nothing arrives within a few minutes, check the spam or promotions folder first, then request a fresh verification email from the sign-in page. Older links stay valid for a limited time, so use the newest one. Once verified, you're dropped onto the Welcome screen.

## Common signup failures and what causes them

**The password is rejected with no obvious reason.** Check the character count before anything else. Twelve characters is a hard floor, and a 10-character password with every other rule satisfied still fails.

**The Sign up button does nothing.** The form depends on JavaScript, cookies, and reCAPTCHA. Ad blockers and privacy extensions are the usual culprits because they block the reCAPTCHA script and the form then has no token to submit. Disable them for this page, or open the registration link in a private window with extensions off. Switching browsers is the next thing to try.

**The verification email never shows up.** Corporate mail filters are the most common cause. If you registered with a company address, check with whoever administers the mail server, or register with a personal address and add colleagues to the workspace afterwards. 👉 [Open the make.com sign up form in a fresh browser tab](https://www.make.com/en/register?pc=mation)

**Something generic goes wrong on submit.** Clear the site's cookies, reload, and try again. Repeated failures with accurate details are rare enough that a browser or network issue is the better explanation than the form itself.

## The Welcome page questions

After verification you get five questions: which best describes your role, what industry you're in, how large your organization is, how you'd describe your experience with automating workflows, and what part of your work you wish to automate. Click **Send** when you're done.

Answer them roughly accurately. They shape the templates and suggestions the dashboard puts in front of you. They have no effect on your plan, your credit allowance, or what you're charged.

## Your first scenario after you land in the dashboard

You arrive on the Scenarios dashboard with an empty workspace. Three entry points matter: **Create a new scenario** in the middle, **Templates** in the top menu for pre-built workflows, and the **Apps** panel in the left sidebar, which is where the 3,500+ integrations live.

For a first build, pick something whose output you can verify in one glance: a form submission that creates a CRM contact and posts a message to a team channel is the standard starter because every step is visible. Build it, run it once manually to confirm each module returns data, and only then switch on the schedule. Debugging a live scenario that runs every 15 minutes burns credits while you fiddle.

## What 1,000 credits actually covers

Make changed its billing unit from operations to credits in August 2025, at a 1:1 ratio, so one operation equals one credit. The Free plan's 1,000 credits are therefore roughly 1,000 module runs a month, with three details that decide whether that's plenty or nowhere near enough.

- **Triggers spend a credit every time they check**, whether or not new data turns up. On Free, scenario runs are capped at one every 15 minutes, so a polling trigger left on all month is checked about 96 times a day. Make's own scheduling lesson works out a two-credit scenario on a 15-minute schedule at 192 credits a day, which is roughly 5,760 a month, close to six times the Free allowance.
- **Actions count per item.** A search that returns 10 rows followed by 10 updates uses 11 credits, not two.
- **Routers, filters and error handlers are free.** Splitting a flow with a router or dropping rows with a filter costs nothing, which makes filtering early the cheapest habit to build.
- **Unused monthly credits expire at the end of the month.** On yearly Pro and Teams plans you receive the year's credits up front; yearly Core still gets a monthly allowance.

A three-module scenario running 300 times a month uses about 900 credits, which fits inside Free with room to spare. The same scenario on a 15-minute schedule does not. Prefer instant triggers and webhooks where the app offers them, and set polling intervals to the frequency you actually need.

## Which plan fits

- **Testing the tool, or automating one personal workflow:** stay on Free. Nothing about the signup obliges you to buy, and the credit ceiling is the honest signal that it's time to move up.
- **One person whose work depends on the automation, needing minute-level schedules or more than two active scenarios:** Core at **$12 a month billed yearly** is the first tier that removes both limits, and it comes with 10 times the credits.
- **Automations a business relies on:** Pro adds priority execution, custom variables and full-text log search for about $9 a month more than Core at the yearly rate. It does not add credits at the same tier, so buy it for reliability and debugging, not volume.
- **Several people building together:** Teams adds roles and shared scenario templates. Below that, collaboration means sharing a login, which rarely ends well.
- **SSO, audit logs, custom functions, contractual support:** Enterprise, priced by sales.

Two things to confirm at the point of payment: which credit tier you've selected, since the price scales with it, and whether the yearly toggle is on, because the difference between $12 and $16 a month is the whole annual discount. Neither changes your hosting region, which was fixed at registration.

If you're still deciding, the sensible sequence is to register free, build the scenario you actually need, watch the credit counter for a month, and buy the tier that matches what you measured rather than what a pricing table suggests. 👉 [Create your Make account and start on the Free plan](https://www.make.com/en/register?pc=mation)
