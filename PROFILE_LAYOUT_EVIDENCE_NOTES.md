# Profile Layout Evidence Notes — 2026-12-26

## Scope and evidence status

This is a first-pass source review to guide TIKORA's profile-layout implementation. It is not a claim that all 233 indexed platforms have been visually inspected. The repository's current screenshot register remains 0/233 visually captured. Official documentation is used for product semantics and profile capabilities; it is not substituted for a current visual capture.

## Verified platform-specific distinctions

### TikTok
- TikTok's official help material documents profile-level liked-video visibility and the ability to show or hide liked videos on a profile.
- TikTok defines Friends as followers a user follows back in its Friends Tab documentation; it is not interchangeable with every follower relationship.
- A historical third-party instructional screenshot shows the familiar horizontal Following / Followers / Likes statistics row. Treat this as a layout clue only, not current official visual evidence.
- Official sources:
  - https://support.tiktok.com/en/using-tiktok/exploring-videos/liking
  - https://support.tiktok.com/en/using-tiktok/exploring-videos/friends-tab
  - https://support.tiktok.com/en/account-and-privacy/account-privacy-settings/privacy-and-safety-settings-for-users-under-age-18

### Instagram
- Instagram Help Center identifies the number of followers and following as profile information visible to others.
- Profile content is centered on the user's bio and posts; keep the media grid/content area distinct from relationship metrics.
- Official sources:
  - https://help.instagram.com/347751748650214/
  - https://help.instagram.com/438970006178813/

### Facebook
- Meta's professional-mode guidance explicitly separates friends from followers: people can follow public updates without being friends.
- Profile/page types differ; do not force creator professional-mode, personal profile and business Page layouts into one exact template.
- Official source:
  - https://www.facebook.com/business/learn/lessons/facebook-creator-page

### X
- X Help Center documents Following and Followers as profile-linked counts and lists.
- X's profile content tabs and timeline are a distinct content-navigation pattern; keep them separate from the metrics row.
- Official source:
  - https://help.x.com/en/using-x/following-faqs

### YouTube
- YouTube's channel profile and customization documentation centers channel identity, banner/profile image, links and customizable Home sections.
- Subscriber counts and subscriber-management views are channel-specific; do not assume YouTube exposes the same public follower/following controls as TikTok or X.
- Official sources:
  - https://support.google.com/youtube/answer/6051134
  - https://support.google.com/youtube/answer/3027950
  - https://support.google.com/youtube/answer/3219384

## TIKORA implementation rule

TIKORA's unified relationship-statistics row is a product-level consistency decision:
1. Keep Following, Followers, Friends, Subscribers and Likes in one horizontal five-column row at desktop, tablet and phone widths.
2. Stack each metric's count above its label (vertical pairing inside each horizontal metric column).
3. Allow surrounding profile sections, identity details, action buttons, content tabs and media grids to stack or wrap vertically when the viewport requires it.
4. Do not hide the five metrics in a horizontal scroll strip or let them become a vertical five-item list.
5. Preserve platform-specific content organization and profile-type distinctions rather than copying a brand's exact UI.
6. Keep counts/data semantics separate: Friends means mutual-follow relationships; Subscribers means subscribed audience; Likes means profile/content likes. Do not substitute one count for another.
7. Verify all five metrics at 320px, 360px, 390px, 430px, tablet and desktop widths; inspect long counts, translated labels, accessibility names, focus states, and public/private visibility.

## Remaining research work

- Open each platform's individual research brief and verify its official current profile source.
- Capture authorized, traceable desktop and mobile profile references when access permits.
- Record account type, viewport, capture date, source URL and evidence notes.
- Mark a platform REVIEWED only after evidence is actually inspected. Never infer current layout from a generic landing page or a search-result thumbnail.

Current repository-wide visual capture status remains 0/233 until actual captures are added and reviewed.
