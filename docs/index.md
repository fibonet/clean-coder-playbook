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

If you already know how to write a program, this book is about what
happens when you have to change it. We'll look at how to make the rules
in your code easy to spot and how to test the behaviour you want to
leave alone.

This playbook combines the discipline of structured programming with the
feedback-driven practices of eXtreme Programming:

- Structured programming guides how we construct understandable code.
- eXtreme Programming guides how we safely discover, validate, and evolve it.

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
