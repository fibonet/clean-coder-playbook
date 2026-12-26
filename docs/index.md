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

## Where should you start?

Start with [Principles](principles.md). You'll find two versions of
`submit`. Can either one charge the customer for an empty order?
How much of each function do you need to read to be sure?

Then try the second exercise in
[Object Calisthenics](practices/object-calisthenics-summary.md).
Take a function you know and rewrite it without `else`. Which version
would you rather change?

If you're reviewing code that handles payments, go straight to the
example in your language. The
[JavaScript and TypeScript](guides/javascript.md) guide uses `switch`
to decide whether to issue a receipt or report a declined payment.
In [Python](guides/python.md), see how `match` picks out the transaction
ID for an approved payment or the reason for a decline.

> _"Design and programming are human activities; forget that and all is lost."_  
> Bjarne Stroustrup, 1991
