# Shopify Weekly Reporting

A weekly performance reporting system for a small company, built with Claude.

## The problem

The company already had good data in Shopify and Google Analytics: sales, traffic, orders, conversion and average order value. Nobody looked at it the same way twice, so decisions were reactive. When online sales felt off, nobody could say what to change.

## v1: what I built

**Five KPIs covering the whole funnel.** Sessions (who shows up), conversion (do they buy), orders (how often), sales (what it's worth), average order value (basket size). Five was on purpose. Every extra metric lowers the odds a small team reviews any of them.

**Baselines over 30, 90 and 365 days**, so any week's number has context instead of being a number on its own.

**One master Excel tracker.** Each week's Shopify export goes into the same structure.

**A macro built with Claude.** It takes the raw weekly export, cleans it into the tracker's format, adds the new week and updates the scorecard against baseline. That killed the copy-paste step, which is where weekly reports usually die.

**Built for adoption, not sophistication.** Excel over a dashboard tool, because the team already lives in Excel. The review is a 15-minute weekly habit built around one question: what's the bottleneck right now? A notes column records what changed and what to try next.

**How I used Claude.** As a build partner. It helped me design the tracker structure, then wrote and debugged the macro while I tested it on real exports until it ran clean. I made the calls. Claude made the build faster.

**Outcome.** Reporting went from happening whenever someone had time to happening every week. The company ended up with baselines, a weekly scorecard, and a written record of what was decided and why.

## v2: what I'm building next

Same five KPIs and the same weekly review, with the manual steps taken out:

- **No more exports.** Claude connects to Shopify directly and pulls orders, sessions and products itself.
- **The pipeline is written in Claude Code.** It calculates the five KPIs, compares them to the 30/90/365 baselines, and flags any week that moves outside its normal range.
- **It writes the review.** Every Monday it produces the scorecard plus a plain-English summary of what changed and why it might have, ready for the 15-minute review.
- **It runs on a schedule.** A scheduled Claude task runs it weekly, so nobody has to remember.
- **It runs on a demo Shopify store with fake data**, so the repo works without exposing the real company's data.

## Built with

Shopify, Google Analytics, Excel, Claude
