# HeatShift

**Heat-safety crew scheduling for outdoor work.**

Live demo: https://aazansohail.github.io/heatshift/

Saudi Arabia bans outdoor work in direct sun from 12:00 to 15:00 between June 15 and September 15, and requires employers to monitor workers during high temperatures. Several US states, including California, Oregon and Washington, set their own heat triggers for shade, water and rest. HeatShift turns those rules into a daily crew plan.

## What it does

- **Heat-aware scheduling.** Each crew's direct-sun tasks go into the coolest permitted hours, never inside a ban window and away from Danger-level heat where possible. Shaded and indoor tasks take the hottest hours left.
- **Before vs. after.** Compare the usual plan (everyone starts at 06:00 and works straight through) with the HeatShift plan.
- **Crew alerts.** Pre-shift messages in English, Arabic, Urdu and Hindi for Saudi sites, and English and Spanish for US sites.
- **Compliance log.** Pass, fail and action checks for each site's rules, exportable as CSV.
- **Editable crew plan.** Add or remove tasks and the schedule recalculates.

On a modeled July day in Jeddah, the HeatShift plan moves all 6 crew-hours of sun work out of the ban window and cuts sun work in Danger-level heat from 13 crew-hours to 2, with all 24 hours of work still scheduled.

## How the planner works

A rule-based greedy scheduler:

1. Heat index for each hour is computed with the US National Weather Service formula.
2. For each crew, direct-sun tasks are placed first, longest first, into the contiguous block of free hours with the lowest heat cost. Banned hours are not allowed; Danger-level hours carry a heavy penalty.
3. Shaded and indoor tasks then fill the hottest remaining hours.

## Notes

- Weather is modeled sample data for a July day; crew plans are samples.
- Rules are simplified for demonstration and are not legal advice.
- Translations are drafts and need native-speaker review.

Built by [Aazan Sohail](https://www.linkedin.com/in/aazansohail/).
