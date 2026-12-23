# The Clean Coder's Playbook

Software should be easy to understand, easy to verify, and inexpensive to
change.

You're asked to lower the threshold for free standard delivery from €50 to
€40. You've never worked on the checkout before, but you soon find the
line to change. You try a €45 order. Standard delivery is free.

What does express delivery cost now?

It should still cost €15. All the tests pass. You look for the one that
checks the express rate on orders above the threshold. There isn't one.

Changing one line took a minute. You spend the rest of the morning
tracing how the two rates are calculated and checking that you've
changed only one of them.

## What would make this change easier?

Now imagine you open the function that calculates the delivery charge.
The first thing it does is check whether the customer chose express
delivery. If so, it returns €15.

How much further do you need to read?

That's one way structured programming helps. You can see that an express
order never reaches the line you're about to change.

How do you get there from the code you inherited? This is where two
practices from Extreme Programming (XP) help.

Go back to the start of the morning, while the threshold is still €50.
Write a test that checks the €15 express charge on your €45 order.
Once it passes, refactor the calculation to put the express check first.
Take small steps and run the tests after each one.

Now write a test for free standard delivery on the same order. Watch it
fail. Lower the threshold and run both tests again. Both should pass.

If you already know how to write a program, this book is about what
happens when you have to change it. We'll look at how to make the rules
in your code easy to spot and how to test the behaviour you want to
leave alone.

The guidance is for engineering judgement, not a catalogue of rituals. Apply
it in context, challenge it with evidence, and prefer the principle behind a
rule over mechanical compliance.

## Explore the Playbook

- [Principles](principles.md) - durable guidance for everyday design and
  engineering decisions.
- [JavaScript and TypeScript](guides/javascript.md) - language-specific
  conventions and examples.
- [Python](guides/python.md) - language-specific conventions and examples.

Use the principles when designing code, reviewing changes, and establishing
team conventions. The language guides turn them into concrete conventions and
examples for each language.

> _"Design and programming are human activities; forget that and all is lost."_  
> Bjarne Stroustrup, 1991
