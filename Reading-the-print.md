# Reading the print

Each bar is 3 lines printed slow, fast, slow, all left to right, at the PA
value printed next to it. Look at the top under a light from the side.

**Left end, where it speeds up: push**

- PA too low: thin right after the change
- PA too high: bump right after the change
- Push is the bar that stays even

**Right end, where it slows down: pull**

- PA too low: bulge just before the change
- PA too high: thin just before the change
- Pull is the bar that stays even

Push and pull can come from different bars. With
[dual_pa](https://github.com/VcikeyTheCoder/dual_pa):

```
[dual_pa]
push_pressure_advance: 0.058
pull_pressure_advance: 0.049
```

If they're the same bar, just use it as your normal `pressure_advance`.
Print it twice before trusting a difference between push and pull.
