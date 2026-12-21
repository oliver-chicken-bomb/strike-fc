# Strike FC ⚽ Design Decisions & Iteration

**By Oliver (7th Grade)**

I love soccer. I play club soccer and I play for my school. I also play FIFA Mobile all the time, so I wanted to see if I could make my own 3D soccer game.

One of the first things I asked for when I was making Strike FC was to make the red team worse.

Later, I wrote this.

> Also make the other team good enough to where I can't just dribble them all. And they actually know how to defend and attack and pass well. But I can still score goals and do good moves on them.

I wanted to be able to do a spin move and get past a defender. I just didn’t want to be able to hold down sprint and get past **all of them**.

---

## 🥅 Why would I pass if I could just shoot?

Strike FC started out as a 7v7 game. I played as Blue against Red.

One problem I noticed was that I could shoot from super far away and still score. Scoring a goal from that far out is cool. But if I can do it all the time, why would I even bother passing the ball up the field?

I asked for the goalkeepers to get better at saving shots, especially from far out. I also wanted them to actually dive so I could see how they got to the ball.

## 🎯 The part I’m most proud of

The funny thing is, after spending all that time trying to make it harder to score, the thing I’m most proud of is how many different ways I gave myself to shoot.

In Strike FC, I can press **R** to switch between four shots. There’s the **normal shot**, a **finesse shot** that curves, a **driven shot** that stays low and goes fast, and a **chip** that lifts the ball over the keeper.

Say I play a through ball and my striker gets to it first. Now it’s just me and the keeper. If he comes running out, I could chip it over his head. But if he stays back, I might try to curl it into the far corner instead.

I like that I can play the exact same through ball twice and want to take two completely different shots.

## 🧤 I changed my mind about stealing from the keeper. Sort of.

I wanted to be able to steal the ball from the goalkeeper if he took too long to pass it. Then I saw him catch the ball, drop it and immediately lose it.

Technically, I could steal it from him. That was what I’d asked for. But come on, he just saved it.

So I split it up into three situations.

- If the ball rolls to his feet and he stands there too long, I can go take it.
- If he catches it in his hands, he gets to throw it or punt it.
- If it’s a goal kick, I have to wait until he kicks it before I can go after the ball.

For my goal kicks and throw-ins, I wanted to pick who got the ball. I asked for a little blue circle to show up around the player when I moved my mouse over him. That way I could tell who I was about to pass to before I clicked.

And if I get time to pick somebody, Red should get that time too.

## 🏃 What if I want to pass to nobody?

Say my teammate is running past a defender. If I pass straight to where he is right now, he might have to slow down to get the ball. By then the defender can catch up.

That’s why I wanted a through ball. I can play the ball into the empty space ahead of him and let him run onto it. Now I have a reason to watch where my teammates are going.

That also gave me a reason to care about offside. If I wait too long to make the pass, my teammate might already be past the defense. I wanted the referee on the sideline to actually raise his flag so I could see why the play stopped.

## 🟨 Would I risk a red card here?

I wanted two different ways to tackle. For the standing tackle, I pictured the player sticking one foot out to poke the ball away. It’s safer, but there’s a good chance I miss. A slide tackle reaches farther and has a better chance of winning the ball. It’s also more likely to cause a foul.

Then I started thinking about what I’d do if somebody got past me and was running straight at my goalkeeper.

If the worst thing that happens is they get a free kick, I might as well foul them. I just stopped what was probably going to be a goal.

So I made a rule for Strike FC. **If you foul someone who’s through one-on-one with the keeper, it’s a straight red.** I actually asked for this twice. I wanted it to be guaranteed, even if another defender was somewhere nearby but too far away to stop the play.

Now I have to decide if I really want to try that tackle and risk playing the rest of the game with ten players.

## 🎥 The replay ended too soon

When I first asked for more realistic graphics, I got pretty specific about the players. I wanted to see the folds in their jerseys, the team crest and even individual strands of hair. A couple of versions later, I’d narrowed it down.

> their face is fine except for the hair

Some of them had bald spots.

But one of the things that made the game feel more real to me was changing when the camera cut away.

The replay used to end right when the ball went in. That’s the part I wanted to watch! I wanted to see the ball hit the back of the net, stretch it out and bounce back onto the grass.

I picked one camera angle from pretty far out so you can see the shot, the keeper diving and the ball hitting the net all in the same view. Then the scorer runs to the corner, slides on his knees and his teammates come running over.

I noticed the same thing with fouls. One second you’d get tackled and the next second everybody was lined up for a free kick. I wanted the player to stumble and hit the ground first. Then you see the ref hold up the card. If it’s a second yellow, you see him show the yellow and then the red.

## ⚽ Eight more players changed the game

Going from 7v7 to 11v11 meant adding eight players. I also made the field way bigger. It went from 76 × 46 meters to 106 × 68 meters. That’s more than twice as much space to play in.

And this is where I asked for Red to get better.

I could dribble through too many players. What I wanted was for one defender to come at me while another one covered the space behind him. That way, if I got past the first guy, I’d still have a decision to make.

Do I try to beat the second guy too? Or did he just leave my winger wide open?

I also wanted Red to be good when they had the ball. They needed to look for open teammates and pass around me. And if Red was going to do all that, my teammates needed to make better runs so I’d have somebody to pass to.

## 💭 Is Red good enough yet?

Honestly, I still think they’re a little too easy.

Getting the AI to be the right amount of challenging has been the hardest part of making Strike FC. I want Red to be tougher, but I remember how it felt when I first started and wanted to make them worse. If they win every tackle and I barely ever get to try any of those shots I spent time adding, what’s the fun in that?

Here’s how I’d test the next version.

I’d start two games and try the same run down the middle in both.

In the first one, I’d just sprint straight at the goal. In the second, I’d try to pull a defender toward me, spin past him and play a through ball when the next defender came over.

If I got just as far by holding down one key, I’d still have some work to do.

But if that second play got me one-on-one with the keeper and he saved my chip, I’d want to try it again. Maybe this time I’d go low.

If I’m already thinking about what shot I’ll try next time, that’s about how good I want Red to be.
