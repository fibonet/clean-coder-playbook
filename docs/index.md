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

Suppose a colleague asks you to take out the early return. Your team
allows only one `return` per function.

Say the shop takes payment in several currencies. You work out the
delivery charge in euros and convert it to the customer's currency
on the last line. With just one `return`, it's easy to see that no
order skips the conversion.

What if the shop only takes euros? You set `charge = 15` for express
delivery and return `charge` at the end of the function. Now you have
to check that nothing between those two lines makes express delivery
free.

When you try a rule from this book, put the two versions side by side
in a code review. What can you see at a glance now? What do you have
to trace through the code?

## Where should you start?

Start with [Principles](principles.md). When you get to “Simplicity”,
stop at the first version of `shipping_cost`. The shop charges a flat
rate for delivery. How would you add the €15 express option?

Then try the eighth exercise in
[Object Calisthenics](practices/object-calisthenics-summary.md#8-do-not-use-classes-with-more-than-two-instance-variables).
You're allowed at most two fields per class. You move the street, city
and postcode out of `Customer` and into `Address`. Now `Address` breaks
the rule. Would you split it again?

Here's a change to review. Open
`shippingCost` in the [JavaScript and TypeScript guide](guides/javascript.md#control-flow)
or `shipping_cost` in the [Python guide](guides/python.md#control-flow).
Swap the first two checks.

Can you still order this book as a download without giving a delivery
address?

> _"Design and programming are human activities; forget that and all is lost."_  
> Bjarne Stroustrup, 1991
