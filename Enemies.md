# Enemies

In this page we will have models of enemy behaviour.

## Dumb walker

Walks in a single platform from one side to another without even caring about the player, but dealing damage on contact.

## Jumper

The jumper can be following the player or not. Jumps towards the player and waits N seconds.

## Jumper Chaser

The jumper chaser follows the player and when it's near enough, it will jump over the player.

## Dumb flyer

Same as dumb walker but in the air.

## Flying chaser

Follows the player in the air with an optional stop. An example of this kind of enemy are the eyes in Rogue Legacy.

## Cone shooter

Shooting in cone with N > 1 projectiles aiming up.

## Spore spawner

An example could be some kind of flower monster which shots killable spores that slowly fall to the floor, dealing damage on contact.

## Wall walker

This enemy can turn around to follow the whole shape of a platform or a group of platforms.

## Abism emerger

Despite the epic name this enemy can have, it just appears from a gap in the floor or some kind of tube and launches itself to the player direction and exploding on contact with map.

## Platform sniffer

Walks dumbly in a platform until the player steps on the platform and then, it quickly run to the player.

## Flying teleporter

This enemy would teleport in the air from places to places, doing an attack when it's stopped. The attack can be a strike of a good number of shots. 

## Cover shooter

Has two states, one with smaller collision box and hence is able to cover behind tiles. Example would be a human shooter.