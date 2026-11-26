# PortalRules

Step into a portal and click a destination on the map. Keep a portal for yourself, share it with your clan, or open it to everyone.

## Showcase

<a href="https://i.ibb.co/RpKBZKGV/portalmap.png"><img src="https://i.ibb.co/RpKBZKGV/portalmap.png" alt="Portal destination map with accessible portals and a favorites list" width="620"></a>

*Click a portal pin or a favorite to travel there.*

| <a href="https://i.ibb.co/d0HPpqWP/portalmap2.png"><img src="https://i.ibb.co/d0HPpqWP/portalmap2.png" alt="A destination pin selected on the portal map" width="320"></a> | <a href="https://i.ibb.co/v6qPM7bq/portaliconshowing-notteleportable-coins-myportal-tag-andstuff.png"><img src="https://i.ibb.co/v6qPM7bq/portaliconshowing-notteleportable-coins-myportal-tag-andstuff.png" alt="Close-up of a portal pin with its tag and Coin fare" width="230"></a> |
| --- | --- |
| Browse destinations from the portal you entered. | Check the pin for a tag and any cargo fare. |

[![The map centers on a portal when its favorite entry is highlighted](https://i.ibb.co/8SXKw7B/favoriteportalhover.gif)](https://i.ibb.co/8SXKw7B/favoriteportalhover.gif)

*Hover over a favorite to find it on the map.*

### Portal access

[![A player cycles through the access modes on a portal](https://i.ibb.co/gMtyYSpp/portalmodechange.gif)](https://i.ibb.co/gMtyYSpp/portalmodechange.gif)

*Press **Left Shift + E** at your portal to cycle through the available modes.*

| <a href="https://i.ibb.co/5XxGzsbk/publicportal.png"><img src="https://i.ibb.co/5XxGzsbk/publicportal.png" alt="Public portal with a Public access label" width="270"></a> | <a href="https://i.ibb.co/0RK1gXMh/taggedportal.png"><img src="https://i.ibb.co/0RK1gXMh/taggedportal.png" alt="Tagged portal showing its connection status" width="320"></a> |
| --- | --- |
| **Public** opens the portal to everyone. | **Tagged** takes you directly to its matching portal. |

| <a href="https://i.ibb.co/NgtYZp1P/clanportalhover.png"><img src="https://i.ibb.co/NgtYZp1P/clanportalhover.png" alt="Clan portal showing its clan and portal limit" width="285"></a> | <a href="https://i.ibb.co/MxYG77C6/inviteportalhover.png"><img src="https://i.ibb.co/MxYG77C6/inviteportalhover.png" alt="Invite portal showing its mode and account limit" width="320"></a> |
| --- | --- |
| **Clan** lets the builder, clan members, and guests travel. | **Invite** lets anyone travel, with separate arrival and departure cooldowns. |

| <a href="https://i.ibb.co/fY1cySWD/clanportalmap.png"><img src="https://i.ibb.co/fY1cySWD/clanportalmap.png" alt="Clan portal pin with a quota label" width="185"></a> | <a href="https://i.ibb.co/8L9MQNWP/inviteportalmappin.png"><img src="https://i.ibb.co/8L9MQNWP/inviteportalmappin.png" alt="An Invite portal pin with the builder's quota label" width="129"></a> |
| --- | --- |
| Clan pins show the shared clan quota. | Builders see their own Invite quota. |

<a href="https://i.ibb.co/FbrMCsPn/invitecooldown.png"><img src="https://i.ibb.co/FbrMCsPn/invitecooldown.png" alt="Remaining cooldown displayed for an Invite portal" width="620"></a>

*Check the cooldown before your next Invite trip.*

### Admin and location portals

| <a href="https://i.ibb.co/5WYRJhHF/adminportashowuplwhiledebugmode.png"><img src="https://i.ibb.co/5WYRJhHF/adminportashowuplwhiledebugmode.png" alt="Admin Wood and Stone portals in the Hammer build menu" width="320"></a> | <a href="https://i.ibb.co/KxPfY3Yw/locatoinadminportalglobalkey.png"><img src="https://i.ibb.co/KxPfY3Yw/locatoinadminportalglobalkey.png" alt="A location portal displaying its required progression key" width="320"></a> |
| --- | --- |
| In admin debug mode, build portals from **Hammer → Misc**. | Use **Alt + E** to set a Required GlobalKey. |

[![An Admin portal shows the progression requirement for travel](https://i.ibb.co/gLRRZ0Ww/adminportalrestriction.gif)](https://i.ibb.co/gLRRZ0Ww/adminportalrestriction.gif)

*Require a milestone, such as defeating a boss, before players can use a portal.*

[![A player uses an Admin portal inside a world location](https://i.ibb.co/tpfLhwTr/locationportal.gif)](https://i.ibb.co/tpfLhwTr/locationportal.gif)

*Expand World Data can place Admin portals at locations such as a trader's camp.*

## Getting started

1. Install **PortalRules** and **BepInExPack Valheim 5.4.2360** with your mod manager. For multiplayer, install the same PortalRules version on the host or dedicated server and every client.
2. Build two portals. New player portals default to **Public** with no expiry, so you can travel between them right away. Press **E** to give each a name you’ll recognize on the map.
3. Enter one portal and click the other. On the destination map, right-click a pin to save or remove a favorite. You can save up to **10**. Press **P** on the large map to show or hide portal pins.

**Personal** limits travel to the builder’s account. On an ordinary **Tagged** portal, the builder and eligible clan members can use the connection. Servers can enable **Invite** by raising its limit above zero. The builder or an administrator in debug mode can switch a portal into or out of Invite.

Servers can set portal limits, change the starting access mode, or give Public portals an expiry time. Optional **portal protection** restricts dismantling and protects unattended portals from hostile creatures and collapse when they lose support.

**Coin fares** are off by default. With **Pay** enabled, carrying restricted items such as silver ore through a portal that normally blocks them costs Coins based on their weight and the distance traveled. Cargo the portal already allows travels free.

## Compatibility

- **TargetPortal** conflicts with PortalRules. Enable only one of them.
- **Clan** supplies membership for Clan access. **YouAreNotWorthy** can check progression requirements per character. Without it, Admin portals use shared world keys.
- **CurrencyPocket** or **EndosCoinPurse** can pay fares from a wallet. Use one wallet mod at a time.
- **STUWard** controls damage and dismantling inside its active wards. PortalRules protection applies outside them when enabled.
- **Crossplay** uses PlayFab accounts for ownership and Invite cooldowns. The overall account portal limit applies only to Steamworks sessions.

[Player guide](https://github.com/sighsorry1029/PortalRules/blob/main/docs/user-guide.md) · [Server settings and portal limits](https://github.com/sighsorry1029/PortalRules/blob/main/docs/server-guide.md) · [Location and blueprint setup](https://github.com/sighsorry1029/PortalRules/blob/main/docs/server-guide.md#world-editing-mods) · [Report an issue](https://github.com/sighsorry1029/PortalRules/issues) · [Discord](https://discord.gg/jkcJCq2sK5)
