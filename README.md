
# Custom Classrooms for Just Natsuki

A fan-made classroom-switching submod for [Just Natsuki](https://github.com/Just-Natsuki-Team/NatsukiModDev), built in Ren'Py 6.99.

![Custom Classrooms gameplay preview](/media/custom-classrooms.gif)

> [!WARNING]
> **This is an unofficial fan-made submod for Just Natsuki. It is not affiliated with the Just Natsuki team.**  
> The developers are **not responsible for troubleshooting this submod** or problems caused by installing it.  
>
> > Before installing, **please back up your persistent data:** [How to back up your JN persistent file](https://github.com/Just-Natsuki-Team/NatsukiModDev/wiki/04:-FAQ#can-i-back-up-my-save-data--how-do-i-find-my-persistent)

*Seriously please for the love of god it takes like zero effort, just back up your persistent file (it is a really good habit)*

---

## What is this?

**Custom Classrooms** adds a new HAPPY+ mechanic to Just Natsuki under the "Extras" menu:

- help Natsuki install up to 99 custom classrooms (while keeping the default classroom!)
- adds a gift-giving scene directly inspired by custom outfits, with dialogue for 4 affinity tiers
- remembers your classroom between startups, even when leaving the "classroom" location
- plays nice with JN's machinery: gift-giving, holidays, special events, etc.
- keeps all custom furniture options for every classroom
- **You pick!** lets Natsuki choose the room herself. (She might be perfectly happy where she is, actually!)
- BONUS: includes a starter classroom, courtesy of the exceptionally-talented Wowm!

Put the classroom pack where it belongs (whether JN is running or not), and within a minute she'll notice and do the rest!

### ...But why did you build this?
Custom music and custom outfits give us quite a lot of freedom over how we spend time with Natsuki. I saw a way for the classroom to have much the same flexibility (and *without* replacing vanilla artwork, which never sat right with me). And I wanted adding a new classroom option to really **feel like giving her a present**, not just installing some asset pack! (Who doesn't love giving her more stuff she wants?)

To do it, I re-envisioned the classroom through tying together these three mechanics:
- **gifting content** to Natsuki in-universe
- the **custom outfits** framework for swapping assets
- giving **.nats files** more stuff to do

Frankly put, there are too many good replacement classrooms out there for you to have to choose one at a time. Hopefully, this submod encourages more of the great optional artwork I've seen in the community. I want to broaden the appeal of sprite-packers and users showing off their talents and sharing more custom content!

### Great! How do I unlock it?

- Reach HAPPY affinity or higher.
- Add any classroom.nats file to the Characters folder.
- Once successful the first time, she'll point out the new Extras option.

**Making your own classroom?** [See this tutorial.](https://github.com/Zhaumbie/Custom-Classrooms-for-Just-Natsuki/wiki/Making-a-Classroom-Gift) If you already have the files, it's dead simple and takes under a minute.

---

## Installation

1. Just to beat that dead horse, **back up your persistent data first.** [Here's how to back up your JN persistent file.](https://github.com/Just-Natsuki-Team/NatsukiModDev/wiki/04:-FAQ#can-i-back-up-my-save-data--how-do-i-find-my-persistent)
2. Download the latest [release.](https://github.com/Zhaumbie/Custom-Classrooms-for-Just-Natsuki/releases/latest)
3. Copy my .rpy script into your `game/submods` folder.
4. Make your own .nats file, or copy the included `Wowms Gothic Room classroom.nats` into your JN `characters/` folder.
5. Launch **Just Natsuki**.
6. Be HAPPY-tier or higher, then wait under 60 seconds for her to notice it.
7. After the gift scene, go to Extras → **Want to change your classroom?** and give the new room a look.

## Frequently Asked Questions
Wanted to cover all the angles, so [I wrote a whole other page for that.](https://github.com/Zhaumbie/Custom-Classrooms-for-Just-Natsuki/wiki/Custom-Classrooms-FAQ)

---

## Uninstallation

1. Close **Just Natsuki.**
2. Delete `game/submods/custom_classrooms_v1.rpy` and its `.rpyc` counterpart, if present.
3. You can keep `custom_classrooms/` if you want to keep the artwork for later.

Removing the script doesn't erase its saved classroom records.

---

## Bug reports

If you run into a bug, please report it in this repository and include:

- what happened
- what you were doing right before it happened
- the traceback, if the game threw one
- any house rules in play at the time

Basically... if it breaks, bring me your receipts.

## Credits

- **Team Salvato** for Doki Doki Literature Club
- The **Just Natsuki Team** for their hard work on this mod
- Wowm, one of my OGs, who graciously donated her Gothic Room Set to the cause 
