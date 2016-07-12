A few helpful questions to ask yourself when testing new (or revised!) code:

### Function
* Is the behavior correct if the action is taken once?
* Is the behavior correct if the action is taken twice?
* Can the action be undone? Is the behavior correct?
* Does the action get stored correctly from a data perspective?
* Does this action trigger any transactional messages, email or SMS?

### Perspective
* Is the behavior correct if you are coming from outside the US? Check using [TorGuard, our VPN service](https://github.com/DoSomething/phoenix/wiki/VPN-Server-for-Testing-International-Sites).
* Is the behavior correct for members and admins?
* Is the behavior correct for [different levels of admins](https://www.dosomething.org/admin/people/permissions)?
* Is the behavior correct for people who are logged in or logged out?
* Is the behavior correct for existing users?
* Is the behavior correct for new users?

### Dependencies
* Where else is this code referenced? (e.g. Kudos appear on the action page, in onboarding, on the permalink, on the user profile)
* Where else is this content referenced? (e.g. email digests pulls DO IT tips from Phoenix, the mobile app pulls in the campaign header photo)

### Aesthetic
* Does this adapt to be responsive on mobile (Android and iOS) vs. desktop?
* Does this look correct across browsers? You can test on [browserstack.com](https://www.browserstack.com/start).

