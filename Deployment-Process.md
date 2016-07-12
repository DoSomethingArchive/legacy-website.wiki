
### Test Upon Merge Process
- As pull requests get approved, merged, and deployed to staging, devs will test their PRs on staging and address any apparent issues. Every PR approved and merged requires a deploy to staging and manual testing on staging.

If PRs affect the campaign template, the following testing-worthy campaigns exist:

- TEST OPEN CAMPAIGN: https://staging.dosomething.org/us/campaigns/test-campaign
- TEST OPEN CAMPAIGN (BONUS!): https://staging.dosomething.org/us/campaigns/patient-playbooks
- TEST CLOSED CAMPAIGN: https://staging.dosomething.org/us/campaigns/closed-campaign
- TEST SMS CAMPAIGN: https://thor.dosomething.org/us/campaigns/pregnancy-text

If a PR affects the global experience, the code can be tested on Staging or Thor, faking a non-US experience. To use our VPN service, follow [these directions](https://github.com/DoSomething/phoenix/wiki/VPN-Server-for-Testing-International-Sites).

Staging can be used to test most all PRs. However, PRs that need to be tested for performance (ex. queries or code that works across reportbacks) should be tested on Thor since there is a more content. Additionally, PRs that require testing on more realistic/newer content (ex. current sponsor logos) should be tested on Thor.

### Daily Deploy Process
- deploy process begins at 9:30 AM M - Th, with Fridays optional
- :nami: deploys the latest version of Staging to Thor first thing in the morning
- :nami: deploys production upon confirming all items in _DEPLOY CHECKLIST_

### Deploy Checklist
If a Thor deploy results in the following, you are good to deploy!
- “Thor Suite - Start” AND “Execute All Tests Suite” Ghost Inspector notifications appear in #deploys with _passed_ test status
- 4 transactional emails (user registration, campaign sign up, reportback confirmation, and forgot password) and one ZenDesk ticket post to #ghost-inspector
- :fantini: AND/OR :nami: AND/OR :andrea: AND/OR :jen: receives a text

### Additional Deploy Process
It’s sometimes helpful to deploy more than once per day. If this is the case, the person who is promoting the second (or third) deploy will spearhead the process by:
- Deploying the latest version of staging to Thor
- Confirming all items in _DEPLOY CHECKLIST_
- Deploying to production