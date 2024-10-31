This page is about mod config options.

"projectile_hit_points"
How much shield tolerance a projectile does. applies to all projectiles as of now.

"firework_hit_points"
How much shield tolerance a firework rocket does.

"block_explosion_hit_points"
How much shield tolerance a non-entity explosion does.

"indirect_magic_hit_points"
How much shield tolerance an indirect magic source does.
Indirect magic sources are non-status effect magic sources like splash potions and lingering potions.

"default_entity_hit_points"
How much shield tolerance a melee attack from a non-player entity does.
This is overridden by the entity power hit tags and item power hit tags.

"block_parry_enabled"
If True, timing a block within a certain number of ticks ("block_parry_tick_window") will not take away shield tolerance points.
Goes well with Guarding's shield parry feature.

"block_parry_tick_window"
Used in block parrying. the time you have from the beginning of blocking to successfully trigger a block parry, in game ticks.
By Default, this is 3 to match guarding's parry time.