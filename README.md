# Lighthouse

Automated Lighthouse performance audits (desktop + mobile) with median-based threshold validation, retry logic, and Slack notifications.

## How it works
- Runs 3 Lighthouse audits per platform; recalculates medians and validates against thresholds.
- If thresholds miss, runs 2 more audits and validates across all 5 runs.
- Publishes a GitHub Step Summary and (optionally) a Slack notification.

## Run
- **Manual:** Actions -> Lighthouse -> Run workflow (set 	arget_url, toggle Slack).
- **Scheduled:** Weekdays 09:00 MYT (01:00 UTC).

## Thresholds
| Platform | Performance | Accessibility | Best Practices | SEO |
| -------- | ----------- | ------------- | -------------- | --- |
| Desktop  | >=80        | >=89          | >=80           | >=69 |
| Mobile   | >=45        | >=89          | >=80           | >=69 |

Configured in alidate-thresholds.js.
