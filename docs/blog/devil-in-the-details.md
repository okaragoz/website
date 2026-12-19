---
title: "The Devil in the Details: Why More Detail Can Explain Less"
date: 2026-12-19
excerpt: "A reviewer once asked me what my wrinkle ridges were made of. The honest answer was that the thing I had measured could not tell anyone, and that this was not a gap in my data. Robert Batterman wrote a book about why."
image: "https://images.unsplash.com/photo-1589307579417-cae6cbac05dc?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&q=80&w=2000"
category: blog
tags: ["blog"]
---

# The Devil in the Details: Why More Detail Can Explain Less

A while ago I wrote a paper arguing that the spacing of wrinkle ridges around Tharsis tells you how weak the layer beneath them had to be. The ridges sit roughly forty kilometres apart over an enormous area, that spacing is set by the mechanics of the layer the whole system slides on, and running the models backwards gives a bound: below about 10<sup>18</sup> pascal seconds. Comfortable so far.

Then came the obvious question, and it came from more than one direction. Fine, but what is the layer actually made of?

I think the layer is salt, and I also had to write, in the paper, that the mechanics cannot establish that. Hydrothermally altered clays get to the same viscosity, and nothing in the spacing of the ridges distinguishes one from the other. The argument for salt rests on separate evidence that evaporites were forming on Mars at the right time, not on anything the ridges themselves say.

For a while that felt like a weakness in the work, the kind of thing you hope a reviewer will skim past. It is not. It is a structural feature of the kind of explanation I was giving, and there is a book about it: Robert Batterman's *The Devil in the Details*, published in 2002. It is a philosophy of physics book, it is not an easy read, and it changed how I think about what my own models are for.

## Two kinds of why

Start with the thing the book turns on, which you can get at without any physics.

Suppose a bridge falls down, and you ask why that particular bridge fell down on that particular Tuesday. The answer will be a story about this bridge and nothing else: a weld that was wrong, a load nobody planned for, water in a place it should not have been. More detail genuinely helps. Every fact you add about that specific bridge gets you closer to an answer.

Now ask the other question, which sounds similar and is not. Why do bridges of this type always fail in the same way, whatever they are made of and whoever built them? That question is not about any particular bridge, and the detailed story about the weld is now worse than useless, because it is about one case and the question is about all of them. If I answer by telling you about the weld, I have not answered a harder version of your question. I have quietly replaced it with an easier one.

Batterman calls these type (i) and type (ii) why-questions, and his point is that we mostly only have a theory of explanation for the first kind. The standard picture of science says explaining means finding the causes and tracing the mechanism, and for type (i) that is right. For type (ii) it fails, and it fails in a particular way: adding detail does not strengthen the explanation, it changes the subject.

Which means the second kind of question needs its own method. You are not being asked what happened here. You are being asked why it did not matter what happened here.

## Universality

The physics name for this is universality, and the standard example is strange enough to be worth stating plainly.

Take water near the point where liquid and gas stop being distinguishable. Measure how certain quantities behave as you approach that point, and you get a set of numbers, the critical exponents. Now take a piece of iron and heat it until it loses its magnetism, and measure the equivalent quantities there. You get the same numbers.

Not similar numbers, the same ones. A fluid and a magnet, with nothing in common at the level of what they are made of, behave identically near their critical points.

Universality has two parts, and the first explains the second. The first is that almost all of the detail turns out to be irrelevant: the shape of the water molecule, the atomic spacing in the iron, the strength of the bonds, all of it drops out. The second is the consequence, that systems with completely different ingredients fall into the same behaviour. Once the details are irrelevant there is nothing left to distinguish them, so of course they agree.

So the explanation of a type (ii) question has a shape you would not expect. It is not an account of what is going on in the system. It is an argument about which features of the system do not reach the answer, and why they fall away. The explanation is made of absences.

## How you get there: taking things to the limit

The way physics actually produces these arguments is by taking limits, and this is where Batterman's title comes from. You do not explain universality by modelling a real system more carefully. You explain it by pushing some parameter to a limit that no real system occupies, and looking at the structure that survives.

The critical point is the sharp case. In the mathematics, the non-smooth behaviour that marks a phase transition will not come out of a system with a finite number of particles at all, so you take the thermodynamic limit: the number of particles and the volume both to infinity, with the density held fixed. At a critical point even that does not rescue it, because the correlation length diverges and fluctuations stop being negligible at any scale. Batterman's word for this is that the thermodynamic limit is singular there.

Every kettle in the world contains a finite number of water molecules. The infinity is not there. And yet refuse the limit, on the grounds that it is unphysical, and the explanation goes with it.

This is the part that took me longest to accept, because it inverts the usual apology. We are trained to treat an idealisation as a convenience we would drop if we had better computers: the frictionless plane, the infinite half-space, the two-dimensional section through a three-dimensional experiment. Batterman's claim is that in cases like this the idealisation is not a cheaper substitute for the real thing. It is where the explanation lives. Take the limit away and you do not get a more accurate account of boiling, you get no account of boiling.

## The rainbow

The example that made it click for me is in the sky a few times a year.

Geometrical optics, light as rays, does a good job on rainbows. Descartes worked out that sunlight entering a raindrop, bouncing once off the back and coming out again leaves at a scattering angle with a minimum at 138 degrees, which is the 42 degrees from the anti-solar point that you actually look along, and no ray comes out inside that. The edge is the bow. On the ray theory, the intensity along that edge is infinite.

It obviously is not, since rainbows are pretty rather than lethal.

The fix is to treat light as waves, and the wave calculation gives a finite brightness. It also gives something the ray picture has no room for at all: the faint extra bands sometimes visible inside the main bow, the supernumerary bows, which come out of the wave solution for free.

Which brings up the question that matters, because ray optics is supposed to be what wave optics turns into when the wavelength gets small compared with everything else. Sunlight's wavelength is tiny compared with a raindrop. So why does the ray answer not merely become slightly inaccurate near the rainbow angle? Why does it blow up?

Because that limit is singular: the behaviour at the limit is not the behaviour on the way to it, and no amount of refining the ray calculation will reach the wave answer, because what you want does not exist in the ray theory at all. The rainbow lives in the gap between the two descriptions.

Michael Berry, whose work runs underneath a lot of this book, made the general point: where the limit between two theories is singular, interesting structures live, and they belong to neither theory on its own. If the limit is smooth, the new thing is just the old thing with a correction and nobody needs new concepts. If it is singular, you need a way of thinking that borrows from both sides.

This is also where the book earns its last chapter. Emergence is normally explained in terms of parts and wholes, the idea being that a whole has properties its components do not, and Batterman's claim is that the part and whole story is not the essential thing and sometimes not present at all. What makes a property genuinely emergent rather than merely resultant, on his account, is that it sits at a physical singularity. The rainbow is his clinching case, because the singularity in the ray theory has nothing whatever to do with parts composing a whole. As he puts it, there are no parts in this case.

## What it did to my paper

Back to the ridges, because this is where the book stopped being an interesting read and started being a referee.

The uncomfortable consequence runs like this: if a pattern is universal, it is universal precisely because the details of the system dropped out of it. And if those details dropped out, then the pattern cannot be used to recover them. You do not get to have it both ways. The same property that makes the spacing of the ridges a robust measurement of the mechanics makes it silent about the chemistry.

Geologists have a word for the local version of this, equifinality: different histories converging on the same end state, so the end state cannot tell you which history you are looking at. Batterman's framing explains where it comes from. In the asymptotic regime the system has forgotten most of what it started with, which is exactly why the pattern is reliable, and exactly why it does not testify.

So a universal pattern is strong evidence about some things and no evidence at all about others, and knowing which is which is the whole skill. The useful division is between the parts of the result that are universal and the parts that are not. Shapes, exponents, wavelengths and planforms tend to be universal. Absolute amplitudes, prefactors, onset times, the actual numbers that come with units attached, tend not to be. If you want to make a claim about a mechanism, that is where you have to make it, or on how the pattern shifts when you change a control parameter rather than on the pattern sitting still.

That is not a counsel of despair about my own paper. It sharpens what the paper claims. The forty kilometre spacing bounds the viscosity, and the bound is strong. The identity of the material has to come from somewhere else, and the paper says so. Writing that sentence felt like a concession at the time. I now think it is the most accurate sentence in it.

## The licence it gives the laboratory

There is a payoff in the other direction, and it is the reason I keep coming back to this book.

I spend a lot of time putting silicone in tanks. A few centimetres of polymer standing in for tens of kilometres of lithosphere, an afternoon standing in for ten million years. On the face of it this is absurd. The tank gets the chemistry wrong, the temperatures wrong, the pressures wrong and the gravity right only by accident.

The asymptotic view says when it is allowed anyway. If the thing you are measuring is one of the universal features, then every system in that equivalence class behaves the same, and you are free to use the simplest member of the class rather than the real one. The tank is not a poor imitation of a planet. For that specific observable, it is a legitimate member of the same family, provided the dimensionless groups that govern the behaviour actually match.

That proviso is the whole discipline of it, and it is why the scaling is fixed before a run rather than fitted afterwards. It is also why the licence does not extend to everything the tank does. Ask the model for a universal quantity and it can answer. Ask it for something non-universal and you are just looking at silicone.

## When the clean answer fails

One more thing worth flagging, because it is the place where this stops being philosophy and starts being arithmetic you can get wrong.

Usually you work out how a quantity should scale by counting units. Decide which quantities matter, form the dimensionless combinations, and the functional form falls out. It is the first thing to try and it works more often than it has any right to.

Sometimes it fails, and it fails in a specific way. The clean argument assumes that when some dimensionless ratio gets very small, you can set it to zero and nothing happens. Occasionally you cannot: the answer keeps depending on that ratio however small it gets. When that happens you get exponents that cannot be derived by counting units at all, and have to be found numerically or from the data. Barenblatt is the person to read on this, and the practical lesson is an order of operations. Test the clean case first. Only when it demonstrably fails do you get to claim the interesting one.

I mention it because it is easy to present a fitted exponent as a discovery when the plain dimensional argument would have produced it on the back of an envelope.

## The proverb, backwards

The usual sense of the devil being in the details is that if you do not look closely enough you will be caught out by something small. That reading is fine, and it is not what the book is about.

Batterman's devil is the opposite problem, because for a large class of questions, the ones about why something keeps happening the same way in systems that have nothing else in common, looking more closely is how you lose the answer. The explanation is the argument that the details do not reach the outcome. Produce more of them and you have swapped the question for an easier one without noticing.

What I took from it, in the end, is a habit rather than a doctrine. When I get a result now, I try to ask which kind of question it answers before I decide what it is worth. If it is about one place on one planet, detail is what I need and I should go and get more of it. If it is about why a pattern keeps turning up, then the result is only as good as my account of what dropped out, and any claim I make about the stuff underneath has to come from somewhere other than the pattern itself.

It also means the thing my ridges cannot tell me is not a hole in the work. It is the shape of the answer.

---

### Reference

Batterman, R. W. (2002). *The Devil in the Details: Asymptotic Reasoning in Explanation, Reduction, and Emergence*. Oxford University Press. The type (i) and type (ii) distinction is his, from a 1992 paper and restated in chapter 3; the two marks of universality are in chapter 2; the rainbow runs through chapters 6 and 8. The falling bridge is my example rather than his. He uses a buckling strut and a dice game that draws a Sierpinski triangle, both of which make the point with less melodrama.

On the scaling side, G. I. Barenblatt's *Scaling* (Cambridge University Press, 2003) is the standard treatment of complete and incomplete similarity. The work on singular limits between theories owes a great deal to Michael Berry.

The wrinkle ridge paper is Karagoz, O., Ruh, J. B., Kenkmann, T., and Poelchau, M. H. (2026), *Décollement Rheology Controls Crustal Deformation on Early Mars*, Journal of Geophysical Research: Planets, and there is a plainer write-up of it [here](/research/decollement-rheology-early-mars).
