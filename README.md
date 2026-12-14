# make.com startup discount: is there a coupon code, who gets the free Teams plan, and what you pay after 6 months? (all plans compared)

Make has no public coupon code you can paste at checkout. The discount that does exist is the Make Startup Program: the Teams plan free for up to 6 months with nearly 500,000 credits that Make values at over $1,200, then 50% off any plan for the following 3 months. You apply for it, and the application form decides whether you land 6 months and 480,000 credits or 3 months and 240,000.

What follows is the four eligibility rules Make publishes, the two different sets of numbers that appear on two different Make pages, the mistakes that get an application rejected automatically, and what the bill looks like once the promo ends.

> **Quick verdict:** if your company has raised up to $5 million, is new to Make, and doesn't sell automation as a service, apply before you pay Make anything. You should expect Teams free for up to 6 months (roughly 80,000 operations a month) and half price for 3 months after that.
> 👉 [Check your eligibility and apply for the Make Startup Program](https://f.make.com/startup-program?pc=mation)

## Make's plans before any discount

Make bills in credits, and every module action inside a scenario (adding a Sheets row, fetching Gmail data) counts as one. The pricing page currently shows a free tier plus paid tiers, with credits scaling alongside data transfer at 5 GB per 10,000 monthly credits.

| Plan | What's confirmed on Make's pricing page | Price | Start here |
| --- | --- | --- | --- |
| **Free** | 1,000 credits/month, 2 active scenarios, 512 MB data transfer, 7 days of logs, no Make API or Make Code App | $0 | [Create a Free account](https://www.make.com/en/register?pc=mation) |
| **Core** | Paid tier; extra credits sold in 1,000 or 10,000 bundles, auto-purchase of 10,000 credits available | Listed on the pricing page | [See Core's current price](https://www.make.com/en/pricing?pc=mation) |
| **Pro** | Paid tier; the Startup Program's 50% phase applies to Pro as well as Teams | Listed on the pricing page | [See Pro's current price](https://www.make.com/en/pricing?pc=mation) |
| **Teams** | Paid tier, and the plan the Startup Program covers at no cost for up to 6 months | Listed on the pricing page | [See Teams' current price](https://www.make.com/en/pricing?pc=mation) |
| **Enterprise** | 24/7 Enterprise support, Value Engineering team access, overage protection, advanced security features | Quoted by Make | [See Enterprise details](https://www.make.com/en/pricing?pc=mation) |

Two things the table can't tell you. Monthly and annual billing are both offered, and Make's own pricing FAQ says annual is cheaper without publishing a percentage. And paid tiers are sized by credit volume, so the plan you need is a function of how many credits your scenarios burn, not of the headline price.

## Startup Program: two official pages, two sets of numbers

Make's program page lists four benefits: free access to the Teams plan for up to 6 months, nearly 500K credits included and valued at over $1,200, 50% off the following 3 months on any plan, and access to startup workshops plus priority support. The page's own FAQ breaks it into 80,000 operations every month, free for up to 6 months, then 50% off for 3 more.

The application form at f.make.com puts it differently, in two tiers:

- **6 months free** plus 50% off a Pro or Teams plan with **480,000 credits** (stated as worth over $1,500), if you select your investor from the "Who is your Investor?" list.
- **3 months free** plus 50% off a Pro or Teams plan with **240,000 credits** (stated as worth over $800), if your investor isn't in Make's network or you're bootstrapped.

That second tier is the one that trips people up. Make's marketing FAQ says a startup with no VC, accelerator or incubator can still join and get free access "for up to six months," while the form describes the same situation as 3 months and 240,000 credits. Both pages are official. Plan on what the form shows at the moment you submit, and treat the $1,200 and $1,500 figures as belonging to different pages with different scopes rather than as one number you can count on.

## Who qualifies, and who gets rejected without a human reading it

Make lists four criteria on the program page:

1. You've secured funding of up to $5 million.
2. You have a working company email and website.
3. You're a new Make customer.
4. You don't provide automation as a service.

"Up to $5 million" is a ceiling, not a floor, so a bootstrapped company with zero raised fits the first rule. Agencies and AI-automation service providers don't fit the fourth, and that's one of the two most common rejection reasons alongside a recent payment.

Then the rules that sit outside those four bullets:

- **Existing customers on a paid plan within the last 3 months are not eligible.** One monthly payment can put you outside the program for a quarter.
- **Applications using disposable email domains are rejected automatically.** Use your company domain, not Gmail with a plus sign.

Worth knowing what isn't on either official page: company age and headcount. Some third-party directories list "under 5 years old" and "fewer than 50 employees" as criteria, but neither Make's program page nor its application form mentions them. If someone tells you otherwise, ask for it in writing before you write off your application.

## How to apply without wasting the attempt

1. **Don't upgrade your trial or buy a plan first.** The 3-month exclusion applies to anyone who has paid, so the application has to come before the upgrade.
2. **Create a Make account if you don't have one**, and register with your company domain email. The form's own instructions point new users to a signup link before applying.
3. **Fill in the application** with your company website, funding status and contact details.
4. **Answer "Who is your Investor?" honestly.** If your investor is on Make's startup partner list, select them. If they aren't on the list, type the name; Make says it will reach out. If you're self-funded, say so.
5. **Note the tier the form shows you.** That's the version of the offer that applies to your account, whatever the marketing page says.

👉 [Open the Startup Program application form](https://f.make.com/startup-program?pc=mation)

## What the bill looks like after the free months

Make doesn't publish the discounted prices. Its FAQ on what happens after the promo points to the standard pricing page and says you can switch to any plan once credits run out or the promo period ends. So the honest answer is: 3 months at 50% off list price, then list price.

That means the plan you end up on gets decided by your credit consumption during the free period, and there are real consequences when credits run dry. Make's documentation says scenarios stop running until credits are added, incoming webhooks queue up, and your options are to upgrade, buy extra credits in 1,000 or 10,000 bundles, or switch on auto-purchasing of 10,000 credits (available on Core, Pro and Teams).

Use the six free months to measure, not to celebrate. Build the scenarios you'll actually run in production and check the credit count after a week. Work out the monthly figure, then pick a plan from that number.

👉 [Check what each plan costs once the promo ends](https://www.make.com/en/pricing?pc=mation)

## If you don't qualify

**Annual billing.** Make's pricing FAQ states annual prepayment is cheaper than monthly, though it gives no single percentage. Annual terms also affect downgrades and how long extra credits stay valid, so switch once your monthly credit use has been stable for a couple of months.

**Nonprofits.** Make says it supports non-profit organizations and invites NGOs and NPOs to get in touch for details. No percentage or eligibility checklist is published, so request the terms in writing and compare them against a lower tier paid annually.

**Cut consumption instead of buying up.** Scenario design moves the bill as much as the plan does. Use webhooks or scheduled runs where an app supports them instead of frequent polling, filter records early so later modules process fewer items, and switch off scenarios that no longer do useful work. Staying one tier lower for a year usually beats a bigger plan with a bigger discount.

**Stay on Free while you test.** 1,000 credits a month with 2 active scenarios and 7 days of log retention is enough to prove whether an automation works. The 2-scenario cap is the real constraint, so build the two that matter and delete the rest.

## Questions people ask before applying

**Do I need a VC or accelerator?** No. Make's FAQ says startups without a VC, accelerator or incubator can join if they meet the other criteria.

**Is there a working Make coupon code anywhere?** Discount catalogs that track Make currently record zero active promo codes. The program is the discount.

**What happens after the free 6 months?** 3 months at 50% off any plan, then standard pricing.

**I paid for one month already. Can I still apply?** Not if the payment was within the last 3 months.

**Does the discount apply to any plan?** The free period is on Teams; the 50% phase is described as applying to any plan.

## Which option fits you

- **Raised up to $5M, new to Make, not an automation agency:** apply to the Startup Program first and don't touch the upgrade button until you have an answer.
- **Paid Make within the last 3 months:** the program is closed to you. Measure your real credit burn, then compare annual against monthly on the smallest tier that covers it.
- **Nonprofit:** ask Make for terms in writing before choosing anything.
- **Usage still unpredictable:** stay on Free until you've run a full month of real scenarios, then buy.

Before you submit, confirm three things: the email on the application is on your company domain, your website is live, and no one on the team has paid Make in the last 90 days.

👉 [Apply to the Make Startup Program before you upgrade](https://f.make.com/startup-program?pc=mation)
