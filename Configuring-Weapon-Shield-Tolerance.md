## Outdated, Need to Redo Wiki to reflect changes in version 0.4


**You can edit how much shield tolerance you want on a weapon with tags.**

Axes and swords can't be changed with tags currently.
This will change in a future release.

Tags are as follows:

"power_full_hit"; Deals all 12 points

"power_half_hit"; Deals 6 points

"power_four_hit"; Deals 4 points

"power_quarter_hit"; Deals 3 points

"power_sixth_hit"; Deals 2 points


Additionally, there are some tags for defining "tiers" of shields.
The "shield" tag should just be applied to everything that counts as a shield but doesn't extend ShieldItem in the code.

By Default, a regular shield is disabled for 200 ticks.

"shield_tier_one" has 50 less ticks of cooldown when disabled.
"shield_tier_two" has 100 less ticks of cooldown when disabled.

The Netherite shield from Guarding is in the "shield_tier_one" tag.