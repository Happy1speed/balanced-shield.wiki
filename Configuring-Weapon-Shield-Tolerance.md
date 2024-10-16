**You can edit how much shield tolerance you want on a weapon to deal with tags.**

Tags are as follows:
"power_full_hit"; Deals all points, regardless of shield tier.

The rest are fairly self-explanatory:

"power_sixteen_hit"

"power_twelve_hit"

"power_six_hit"

"power_four_hit"

"power_three_hit"

"power_two_hit"

By Default, swords are in "power_four_hit" and axes are in "power_twelve_hit".
This can be overridden with datapacks.

There are also similar tags for giving entities stronger or weaker hits:
These work just like the weapon tiers. The highest value is always used.

"power_full_hit_entity"; Deals all points, regardless of shield tier.

The rest are fairly self-explanatory:

"power_sixteen_hit_entity"

"power_twelve_hit_entity"

"power_six_hit_entity"

"power_four_hit_entity"

"power_three_hit_entity"

"power_two_hit_entity"


Additionally, there are some tags for defining "tiers" of shields.
The "shield" tag should just be applied to everything that counts as a shield but doesn't extend ShieldItem in the code.
If the Shield Item has one of the tier tags, it's not necessary to add it.

By Default, a regular shield is disabled for 200 ticks.

"shield_tier_one": 170 ticks

"shield_tier_two": 150 ticks

"shield_tier_three": 130 ticks

"shield_tier_four": 100 ticks

The Netherite shield from Guarding is in the "shield_tier_two" tag.

You may also use some tags to define how much shield tolerance ("Charges") a shield has. 
If the shield item is not in any of these tags, _it defaults to 12_.

"tier_one_charge": 6

"tier_two_charges": 8

"tier_three_charges": 12

"tier_four_charges": 16

"tier_five_charges": 20

**Note that "tier_one_charge" is not plural while the other ones are.**


An examples section will be made at some point.