OpenMRS receives two sets of alerts based on the results of the scanning used for the security dashboard. Both alerts are sent roughly at 02:30 UTC. Additionally, whenever new test categories are created, a call for new tests within the categories will be added to both alerts.

## Slack Alerts
Every day, an alert is posted to a channel in the OpenMRS Slack containing the number of failing tests. These are sent regardless of the severity of the failing tests. 

The .yml file responsible for the slack alerts can be found here: [slack-notifications.yml](https://github.com/openmrs/openmrs-contrib-cvss-scanning/blob/main/.github/workflows/slack-notifications.yml)

## Email Alerts
Once a week, on Monday, an email is sent to security@openmrs.org if there are failing tests that meet certain criteria:
* Existing tests that were once passing are now failing, regardless of severity
* New tests that are failing, regardless of severity
* There are failing tests that are CVSS 7.0 or higher (high or critical severity)

The .yml file responsible for the email alerts can be found here: [email_notifications.yml](https://github.com/openmrs/openmrs-contrib-cvss-scanning/blob/main/.github/workflows/email_notifications.yml).