# Hi, I’m Daniel Manita 👋

I program [competition robots](https://danx3mer.github.io/robots/) for **StuyPulse, FRC Team 694**, where I’m the [2027 VP of Software Engineering](https://stuypulse.com/about/leadership/#:~:text=Daniel%20Manita).

## Onlooker

Drive sideways past a ball and try to keep it centered in your camera. Even if the ball stays still, you have to keep turning.

[![As Tumbler moves right, Onlooker turns the robot left to keep its camera pointed at the same ball.](onlooker.svg)](https://danx3mer.github.io/robots/onlooker/)

I wrote [Onlooker’s target lock](https://github.com/StuyPulse/Onlooker/blob/813b23343410c456b8a62cb34932ac45fb6cf349/src/main/java/com/stuypulse/robot/commands/swerve/SwerveDriveLocked.java#L92-L112) in Java for Tumbler, our swerve test robot. While you drive with the left stick, Onlooker uses the latest camera reading to keep the ball centered. Move the right stick and you take over the turn.

**[Drag the target in the demo →](https://danx3mer.github.io/robots/onlooker/)**

## Which ball?

For [EVAde](https://github.com/EVAde-health/EVAde/pull/1), our NASA Space Apps prototype, I built a voice journal for astronauts. Now imagine three balls in front of Tumbler. I tell it, *“Face the ball closest to the wall.”*

Onlooker knows how to turn. How could it tell which ball I meant? That’s what I’d like to explore through [vision-language-action research](https://danx3mer.github.io/research/).

[Portfolio](https://danx3mer.github.io/) · [CV](https://danx3mer.github.io/cv/) · [Get in touch](https://danx3mer.github.io/contact/)
