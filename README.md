# Hi, I’m Daniel Manita 👋

I’m the [2027 VP of Software Engineering](https://stuypulse.com/about/leadership/#:~:text=Daniel%20Manita) for **StuyPulse, FRC Team 694**. I use Java and WPILib to write control loops, process camera data, and plan autonomous routes.

**[Explore my portfolio and try the robot demos →](https://danx3mer.github.io/)**

## One turn on TribecBot

[TribecBot](https://github.com/StuyPulse/Tribecbot) can follow a path perfectly and still miss a ball. The dotted line tracks the center of the robot. The intake sticks out in front, so it swings through a different arc.

[![Three positions on TribecBot’s first turn. The orange intake swings ahead of the robot’s center to collect the yellow balls.](tribecbot.svg)](https://github.com/StuyPulse/Tribecbot/commit/d9e7a800d51d6136f334f435dd25cfd9de54c245)

For our first autonomous pickup at Chezy, I [reshaped the turn in PathPlanner](https://github.com/StuyPulse/Tribecbot/commit/d9e7a800d51d6136f334f435dd25cfd9de54c245) so the roller would sweep through the pile of balls.

## Other projects

- **[Double-jointed arm](https://github.com/StuyPulse/Offseason-Robot-2025/commit/5ceb844d9b050d12987975e47fdd111b2fbe0b28)** — Moving the elbow changes the load on the shoulder. I wrote separate PID controllers for the two joints and logged their corrections to tune the arm.
- **[Onlooker](https://github.com/StuyPulse/Onlooker/pull/3)** — I used camera feedback to keep our test robot facing a target while the driver moved sideways.
- **[EVAde](https://github.com/EVAde-health/EVAde/pull/1)** — I built the voice journal for our NASA Space Apps Challenge prototype. Astronauts could check in by phone or through a browser.
- **[vmcc](https://github.com/Danx3mer/vmcc)** — I wrote a tiny C compiler in C++. Give it `int main() { return 95; }` and it emits `movl $95, %eax` and `ret`.
