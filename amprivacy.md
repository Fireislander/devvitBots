# Privacy Policy — AM Report Tracker

**Effective Date:** December 30, 2026

AM Report Tracker ("the App") is a Reddit Devvit application designed to help subreddit moderators evaluate the effectiveness of their AutoModerator rules.

## 1. Information We Process

The App runs silently on the Reddit Devvit platform and processes only the minimum data required to generate per-rule moderation statistics:

- **Item Correlation Identifiers:** When AutoModerator filters or reports a post or comment, the App temporarily stores the Reddit item ID (`t3_...` or `t1_...`), item type (`post` or `comment`), trigger type (`filter` or `report`), and the triggered rule reason in Devvit Redis so it can match the item to a subsequent human moderator action (approve or remove).
- **Aggregated Rule Statistics:** Per-rule counts (`approved`, `removed`, and `pending`) broken down by item type, trigger type, and UTC date.
- **AutoModerator Configuration:** The App reads the subreddit's `wiki/config/automoderator` page (cached in Devvit Redis for up to 15 minutes) to extract configured `report_reason` and `action_reason` values so user reports are not counted.
- **Webhook Configuration:** A Discord (`discord.com`) or Slack (`hooks.slack.com`) incoming webhook URL configured by a subreddit moderator in the App's subreddit settings.

## 2. Information We Do Not Collect

- The App **does not** store or transmit Reddit usernames (authors or moderators), post titles, post/comment bodies, IP addresses, or any personally identifiable information in its aggregated statistics or webhook reports.
- The App **does not** use third-party analytics, advertising, or tracking services.

## 3. Third-Party Data Transmission

- External HTTP requests are made **only** when a subreddit moderator explicitly invokes the `[am-report-tracker] Send AutoMod Report` action.
- When invoked, the App sends only aggregated rule statistics (subreddit name, selected time range, rule reason, item/trigger type, and approval/removal counts and percentages) to the Discord or Slack webhook URL configured by the subreddit's moderators.
- Data sent to Discord or Slack is subject to the privacy policy of that respective platform and the permissions of the destination channel.

## 4. Data Retention and Deletion

- **Pending item records** expire automatically after **90 days** (or are deleted earlier if the author deletes the item before a moderator acts).
- **Aggregated counters** are retained until a moderator chooses **Reset all counters after sending** in the report form, or until the App is uninstalled from the subreddit.

## 5. Contact

For questions or concerns about this Privacy Policy, please open an issue in the project's GitHub repository or contact the app developer via Reddit.
