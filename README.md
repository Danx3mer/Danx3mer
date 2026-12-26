# Hi, I’m Daniel Manita 👋

I joined **StuyPulse (FRC Team 694)** in 2024. Since then, the team has merged [29 of my pull requests across seven repositories](https://github.com/search?q=org%3AStuyPulse+author%3ADanx3mer+is%3Apr+is%3Amerged+merged%3A%3C%3D2026-12-25&type=pullrequests).

As [2027 VP of Software Engineering](https://stuypulse.com/about/leadership/#:~:text=Daniel%20Manita), I lead our team’s research into computer vision, SystemCore, AdvantageKit, and reusable robot software templates like [Zixi](https://github.com/StuyPulse/Zixi). I also help newer programmers write autonomous routines for [our robots](https://danx3mer.github.io/robots/).

## Onlooker

Drive sideways past a ball and try to keep it centered in your camera. Even if the ball stays still, you have to keep turning.

[![As Tumbler moves right, Onlooker turns the robot left to keep its camera pointed at the same ball.](onlooker.svg)](https://danx3mer.github.io/robots/onlooker/)

I wrote [Onlooker’s target lock](https://github.com/StuyPulse/Onlooker/blob/813b23343410c456b8a62cb34932ac45fb6cf349/src/main/java/com/stuypulse/robot/commands/swerve/SwerveDriveLocked.java#L92-L112) in Java for Tumbler, our swerve test robot. You drive with the left stick. Onlooker turns toward the ball until you take over with the right stick.

I added [PhotonVision](https://github.com/StuyPulse/Onlooker/pull/4) alongside Limelight and timestamped detections so the controller could prioritize the newest camera reading.

**[Drag the target in the demo →](https://danx3mer.github.io/robots/onlooker/)**

## EVAde

For the NASA Space Apps Challenge in NYC, I built [EVAde’s voice agent](https://github.com/EVAde-health/EVAde/pull/1) for astronaut check-ins by phone or browser. I [used session IDs](https://github.com/EVAde-health/EVAde/pull/22) to prevent duplicate alerts. When I submitted the same check-in twice in a local test, it produced one journal entry and one alert.

## Independent research

Does the way a vision-language-action model generates actions affect how it handles negation and step order?

I tested π₀-DROID and π₀-FAST-DROID on three recorded scenes. In one, I kept the camera views fixed and reversed the order in which I asked the models to pick up a red bottle and a spatula. My pilot’s scoring method failed its validity checks, so the comparison was inconclusive.

## 2026 GitHub stats

![Git Wrapped on December 25, 2026. 1,028 commits, 11-day streak, 18 stars, top 2% in Git Wrapped. Busiest month November, busiest day Wednesday. Java 63%, TypeScript 15%, JavaScript 13%, Python 6%, CSS 3%.](github-2026.svg)

[Portfolio](https://danx3mer.github.io/) · [CV](https://danx3mer.github.io/cv/) · [Get in touch](https://danx3mer.github.io/contact/)
