# Standalone RTO & Shift Optimizer

A standalone prototype for planning monthly Emerson RTO days and estimating the pay impact of selected shifts. This is intentionally isolated from the main Salary Planner so it can be reviewed before future integration.

## Current work rules modeled

- Workdays: Monday-Friday; weekends are non-working days.
- Standard shift starts at 2:00 PM.
- Shift start can be moved later, but not earlier than 2:00 PM.
- Nine paid working hours per workday.
- Monthly RTO requirement: 12 days.
- RTO days can be distributed manually; the first 12 working days can also be selected consecutively.
- Flexi-time: 4.5 paid hours WFH followed by 4.5 paid hours in the office.
- Full RTO and WFH days are also selectable.

## Estimate logic

- Night-shift hours are the overlap of the paid shift with 10:00 PM-6:00 AM.
- Estimated NSD pay = hourly base rate × NSD percentage × eligible night hours.
- A night transportation allowance is estimated only on RTO days whose office exit falls within the configured qualifying window.
- The prototype keeps hourly rate, NSD percentage, transportation allowance, and commute buffer editable because exact company payroll rules must be confirmed.

## Important limitations

This is a planning estimate, not a payroll guarantee. It does not assume that all night hours or allowances are payable in every arrangement. Confirm the current Emerson policy, approved shift, attendance rules, and eligibility conditions before relying on the estimates. No data is sent to a server; selections remain in the current browser session.

## Run

Open `index.html` in a modern browser.
