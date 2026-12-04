# Five postures on an access platform: working with a digital manikin in DELMIA

*M1 International Master in Transportation and Energy, INSA Hauts-de-France · Comfort & Ergonomics, DELMIA labs · February 2026*

Ergonomic problems are cheapest to fix before anything is built. Digital human modelling helps with that: you put a virtual person, a *manikin* of a chosen sex, size and population, into the 3D model and check whether a real person could climb, reach, hold and see what the design asks of them. In these labs I used DELMIA's ergonomics apps on Dassault Systèmes' 3DEXPERIENCE platform. I created a manikin to represent myself, placed it on a mobile access platform, and posed it in five working positions, the last two holding a tool.

| | |
|---|---|
| **Course** | Comfort & Ergonomics, DELMIA labs (M1, INSA Hauts-de-France) |
| **Teacher** | Prof. Dominique Deneux |
| **Work** | Individual; report handed in on 20 February 2026 |
| **Software** | 3DEXPERIENCE: DELMIA Ergonomics Evaluation (exercises 1 to 3) and DELMIA Ergonomics at Work (exercises 4 and 5) |

## In short

- **Five exercises:** the manikin standing on the third step; the same with its left hand on the handrail; crouching on the top landing and holding the middle guard-rail with both hands; holding a hand drill; holding a screwdriver.
- **What I practised:** creating a manikin, placing it on a surface, moving its body segments into a posture, and making its hands grasp a rail or a tool.
- **Looking back** (new on this page): the two tool postures are very different. With the drill, the manikin leans over the guard-rail with its arm stretched out at shoulder height; with the screwdriver, it stands upright with the tool at waist height. Putting a number on that difference with a posture score such as RULA, which DELMIA offers, is what I would add next.

## What DELMIA's ergonomics apps do

DELMIA creates manikins of a chosen sex, population, stature and weight, from small (5th percentile) to large (95th percentile) [2]. You place a manikin by clicking a target location or dragging it there, move any body segment with a manipulator, and define how its hand reaches and grasps an object. You can then check the space around it: reach envelopes, clashes, what the manikin can see (a vision window), and whether its centre of gravity stays over its feet, that is, whether it is in balance [2]. The analysis tools go a step further and score postures and loads: RULA for the upper body, shown by colour coding on the neck, trunk, arms and wrists; lifting and lowering; pushing, pulling and carrying; and joint forces and moments [3]. Dassault Systèmes lists EN 1005, ISO 11228-3, RULA and REBA among the standards behind these assessments [1].

These labs covered the first part: creating, placing and posing the manikin.

## The scene

All five exercises use the same **mobile access platform**: a flight of steps with orange treads up to a top landing, guard-rails with a top rail and a middle rail, and castor wheels. Exercises 4 and 5 add a set of **tools and parts** placed in mid-air near the top of the platform: a screwdriver, a bolt, a hand drill, a concrete drill and an air filter. The platform and tools were already modelled in the exercise files; my part was the manikin. The models in the tree carry the prefix `AR_`, my initials.

| # | Task in the lab | Where the manikin is | What its hands do | App |
|---|---|---|---|---|
| 1 | Create a manikin of myself and place it in the middle of the third step | Third step, facing up the stairs | By its sides | Ergonomics Evaluation |
| 2 | Same step, left hand grasping the side bar | Third step | Left hand on the handrail | Ergonomics Evaluation |
| 3 | Crouch on the top of the platform and grasp the middle horizontal bar with both hands | Top landing | Both hands on the middle guard-rail | Ergonomics Evaluation |
| 4 | Grasp the hand drill | At the top, leaning over the guard-rail | Drill held at arm's length | Ergonomics at Work |
| 5 | Grasp the screwdriver | At the top, behind the guard-rail | Screwdriver held at waist height | Ergonomics at Work |

## 1  A manikin of myself on the third step

![Manikin standing on the third step](images/ex1_manikin_on_third_step.jpg)

*Figure 1. My manikin, named after me in the tree on the left, standing in the middle of the third step and facing up the stairs. The tree also shows the rest of the scene: the floor and the platform.*

The first step is to create the manikin and give it a body. DELMIA sizes a manikin by sex, population, stature and weight; you then place it by clicking the spot where it should stand, or by dragging it there.

## 2  One hand on the handrail

![Manikin holding the handrail with its left hand](images/ex2_left_hand_on_handrail.jpg)

*Figure 2. The same step, now with the left hand on the handrail. Here the tree is open to show how DELMIA structures a manikin: under Body come the Head, the Line of sight, the Spine, both arms and both legs, and each of these can be moved on its own.*

<p align="center">
  <img src="images/ex2_view_from_behind.jpg" width="49%" alt="The handrail posture seen from behind">
  <img src="images/ex2_view_from_front.jpg" width="49%" alt="The handrail posture seen from the front">
</p>

*Figure 3. The same posture from behind (left) and from the front (right). The arm reaches forward and up along the rail, at about shoulder height, with the elbow almost straight.*

## 3  Crouching on the top landing

<p align="center">
  <img src="images/ex3_crouching_front.jpg" width="32%" alt="Crouching, seen from the front">
  <img src="images/ex3_crouching_from_stairs.jpg" width="32%" alt="Crouching, seen from the stairs">
  <img src="images/ex3_crouching_side.jpg" width="32%" alt="Crouching, seen from the side">
</p>

*Figure 4. Crouching on the top landing and holding the middle guard-rail with both hands: from the front (left), from the top of the stairs (middle) and from the side (right). The knees are fully bent and both arms reach forward to the rail.*

The side view shows what the posture involves: the hips, knees and ankles are all bent, while both feet stay on the landing and both hands stay on the rail.

## 4  Holding the hand drill

![Manikin holding the hand drill, side view](images/ex4_drill_side_b.jpg)

*Figure 5. The manikin leans over the top guard-rail and holds the hand drill at arm's length, at about shoulder height; the free arm hangs over the rail. The other tools of the exercise sit in mid-air around it: the blue concrete drill, the green screwdriver, the air filter and a small bolt. This exercise uses a second app, DELMIA Ergonomics at Work.*

<p align="center">
  <img src="images/ex4_drill_side_a.jpg" width="49%" alt="The drill posture from the other side">
  <img src="images/ex4_drill_front.jpg" width="49%" alt="The drill posture from the front">
</p>

*Figure 6. The drill posture from the other side (left) and from the front (right), where the outstretched arm points at the camera.*

## 5  Holding the screwdriver

![Manikin holding the screwdriver, front view](images/ex5_screwdriver_front.jpg)

*Figure 7. The manikin stands upright and holds the screwdriver at waist height, close to its body, with the elbow bent. The tree on the left is open to show the tools and parts of the exercise: screwdriver, bolt, hand drill, concrete drill and air filter.*

<p align="center">
  <img src="images/ex5_screwdriver_from_behind.jpg" width="49%" alt="The screwdriver posture from behind">
  <img src="images/ex5_screwdriver_side.jpg" width="49%" alt="The screwdriver posture from the side">
</p>

*Figure 8. The screwdriver posture from behind (left) and from the side (right).*

## Looking at the postures again

*This section is my reading of the screenshots, written after the labs. Angles are estimated by eye, to within about 10°.*

| | Trunk | Working arm | Legs and support | What it would mean for a real person |
|---|---|---|---|---|
| 1 Third step | Upright | Both arms hang by the sides | Both feet on one step, no hand on the rail | Easy to hold, but nothing catches you if you slip on a stair |
| 2 Handrail | Upright | Reaches forward and up to the rail, elbow almost straight | Two feet and one hand | The hand on the rail gives a third point of support |
| 3 Crouching | Bent slightly forward | Both arms forward to the middle rail | Knees fully bent | Deep crouching loads the knees and is hard to keep up for long |
| 4 Hand drill | Bent forward over the guard-rail, about 35 to 40° | Raised to about shoulder height, elbow nearly straight, tool at arm's length | Standing; the free arm hangs over the rail | The most demanding posture of the five: the further the tool is from the shoulder, the larger the moment the shoulder has to hold, and leaning over a guard-rail moves the body's weight towards the edge |
| 5 Screwdriver | Nearly upright | Upper arm close to the body, elbow bent, tool at waist height | Standing | Close to the neutral posture ergonomists aim for: the tool near the body, between waist and chest |

**What a RULA score would say.** RULA (Rapid Upper Limb Assessment) rates each body part in bands [4, 5]: the upper arm from 1 (within 20° of hanging) to 4 (raised more than 90°), the trunk from 1 (upright) to 4 (bent more than 60°), and similarly for the lower arm, wrist, neck and legs. It then combines the bands, together with the load and how long the posture is held, into a final score from 1 (acceptable) to 7 (investigate and change now). In the drill posture the upper arm is raised about 80° from hanging, even more relative to the bent trunk, and the trunk is bent 35 to 40°. Both sit in band 3 or above. In the screwdriver posture the upper arm hangs within about 20° and the trunk is nearly upright, which puts them in band 1 or 2. I did not run DELMIA's RULA analysis during the labs, so these are my estimates, not scores from the software.

## What I would do next

1. **Score each posture in DELMIA** with its RULA analysis, and run the balance check (centre of gravity over the feet) on the drill posture.
2. **Try small and large users.** Repeat the platform postures with a 5th-percentile and a 95th-percentile manikin to see whether both can reach the rails and the tools.
3. **Improve the drill task.** Bring the work closer to the platform or give the drill a rest, so that the arm can stay bent and the trunk upright, then check what the manikin can see with the vision window.
4. **Record the manikin's settings** (sex, population, stature, weight) in the report. My report does not list them, so the postures cannot be rebuilt exactly.

## Files

```
├── README.md
└── images/   the 13 screenshots from my report, in the order of the exercises
```

The screenshots were re-saved without metadata. The 3DEXPERIENCE model files stay on the course platform and are not included.

## References

1. Dassault Systèmes, [DELMIA Ergonomics](https://www.3ds.com/products/delmia/industrial-engineering/ergonomics), product page.
2. Dassault Systèmes, [*Ergonomics Evaluation*](https://www.3ds.com/fileadmin/PRODUCTS-SERVICES/DELMIA/PDF/DM-12848-Ergo-Evaluation-Human-Activities-Datasheet-Equity-Update_HR.pdf), DELMIA datasheet: manikin creation, placement and manipulation, reach envelopes, vision window, balance.
3. Dassault Systèmes, [*Ergonomics Analysis*](https://www.3ds.com/fileadmin/PRODUCTS-SERVICES/DELMIA/PDF/DM-12847-Ergo-Analysis-Human-Activities-Datasheet_HR_01.pdf), DELMIA datasheet: RULA, lifting and lowering, push, pull and carry, biomechanics.
4. L. McAtamney and E. N. Corlett, "RULA: a survey method for the investigation of work-related upper limb disorders", *Applied Ergonomics*, 24(2), 91–99, 1993. [doi:10.1016/0003-6870(93)90080-S](https://doi.org/10.1016/0003-6870%2893%2990080-S)
5. Cornell University Ergonomics Web, [RULA](https://web.archive.org/web/20261013101531/https://ergo.human.cornell.edu/ahRULA.html): the scoring sheet and how to use it (Internet Archive copy; the live page currently fails with a certificate error).

---

*Individual lab work by Ashikur Rahaman for Prof. Dominique Deneux's Comfort & Ergonomics course at INSA Hauts-de-France. The section "Looking at the postures again" was added later.*
