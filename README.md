# BAD UI — The Login Form You Have to Shoot

A browser game I built in my **third week of learning to program** (February 2023), on the theme of "the worst possible user interface".

You type your email and password into a normal-looking login form. The form then "accidentally" saves them into a shooting game, and you have to **shoot every character back into the input fields**, one letter at a time. The form does not enjoy being shot, and it fights back.

---

## How it plays

| Stage | What happens |
|---|---|
| **Email** | The form drifts around the screen; only the correct next letter counts when it hits the field |
| **Password** | The form moves faster and starts talking back (typewriter-style dialogue) |
| **Boss fight** | Your gun is pinned to the corner, your ammo is 500 characters of lorem ipsum, and each hit spawns a **gravity well** that bends your shots. Run out of ammo and the form wins |
| **Ending** | A short monologue from a tired login form, then credits |

**Controls:** right-click the gun to pick it up · mouse wheel rotates it · left-click fires · `R` reloads · choose pistol, shotgun or machine gun at the bottom of the screen.

## Built with

Plain **JavaScript, HTML and CSS** (Bootstrap 5 for the form). There are no frameworks and no canvas: every bullet is a DOM element moved by timers.

| Feature | How it works |
|---|---|
| Projectile movement | Velocity vectors from the gun's angle; shotgun spread is randomised |
| Gravity wells | Each shot is pulled by every well on screen with an **inverse-square** force |
| Hit detection | Checks whether the projectile's centre lies inside the target's bounding box |
| Moving targets | Bouncing movement with edge reflection, and random jumps in the boss fight |
| Game flow | Event-driven stages with scripted dialogue and sound (HTML5 Audio) |

---

## Run

Open `index.html` in Chrome or Firefox. Turn the sound on.
