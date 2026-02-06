The ****waystone**** is a block that allows for the player to instantly teleport. It will only work if fueled by eyes of ender.

<table>
    <th width="308px" colspan="2">Trowel</th>
    <tbody>
        <tr>
            <td colspan="2"> 
                <div align="center"> 
                    <img width="150" height="150" alt="trowel" src="https://github.com/user-attachments/assets/08478ec7-673e-45f2-83ab-ae96359b116a" /> <br>
                    0 charges <br>
                    <img width="150" height="150" alt="trowel" src="https://github.com/user-attachments/assets/acc4f7ea-b66f-4081-8e2e-c0c548aab62f" /> <br>
                    1 charge <br>
                    <img width="150" height="150" alt="trowel" src="https://github.com/user-attachments/assets/0d77c790-17ed-4d8d-9fb8-033deb0147c9"/> <br>
                    2 charges <br>
                    <img width="150" height="150" alt="trowel" src="https://github.com/user-attachments/assets/9862d34c-7b1c-4c2a-9667-cfdd57058b23" /> <br>
                    3 charges <br>
                    <img width="150" height="150" alt="trowel" src="https://github.com/user-attachments/assets/88a5f6d9-282b-4aab-993f-2f642cde5ade" /> <br>
                    4 charges <br>
                </div> 
            </td>
        </tr>
        <tr>
            <td>Rarity tier</td>
            <td>Common</td>
        </tr>
        <tr>
            <td>Durability</td>
            <td>741</td>
        </tr>
        <tr>
            <td>Renewable</td>
            <td>Yes</td>
        </tr>
        <tr>
            <td>Stackable</td>
            <td>No</td>
        </tr>
    </tbody>
</table>


## Obtaining
### Breaking
A pickaxe is required to break the waystone or else its breaking time will increase and it will drop nothing.

### Crafting
A waystone can be crafted using 6 polished deepslate, 2 eyes of ender, and one netherite ingot.

## Usage
### Charging
When placed, a waystone has no (zero) charge. `Using` an eye of ender on it increases the charge by 1 up to 4 charges. At 1 charge, the waystone emits a light level of 3. Each charge increases the light level by 4 for a maximum of 15.

### Compass binding
`Using` a compass on a waystone will bind the compass to that waystone, and will turn the compass into a waystone compass.

### Compass unbinding
`Using` a waystone compass with [Alt Cursor](https://github.com/Execute5468/Orchid-Wiki/wiki/Alt-Cursor) enabled on the waystone that it is bound to will unbind the compass. Alternatively, breaking the waystone will automatically unbind all waystone compasses stored within a player's inventory.

### Teleporting
`Using` a waystone compass on any charged waystone that it is not bound to will consume one charge from the waystone and teleport the player to the waystone that the compass is bound to. The position that the player is teleported to is determined with the same algorithm as the [respawn anchor](https://minecraft.wiki/w/Respawn_Anchor). If no valid position exists, the teleportation will fail and will play an audible fail sound, consuming no charge. Upon a successful `use` of the waystone, a 10 second cooldown will be applied to all compasses held by the player, temporaily disabling its use for teleportation.

### Totem recovery
`Using` a [recovery compass](https://minecraft.wiki/w/Recovery_Compass) on a fully charged waystone will teleport the player's totem of holding to the waystone, consuming all 4 charges. If the player does not have an active totem, the waystone is not fully charged, or the 2 blocks directly above the waystone are obstructed, the recovery will fail, playing an audible fail sound. Upon successful recovery, a 10 second cooldown will be applied to all waystone compasses held by the player, temporarily disabling its use for totem recovery.

### Redstone
A waystone with 1 charge provides a [comparator](https://minecraft.wiki/w/Comparator) output of 3. Each charge increases the signal strength by 4 for a maximum of 15.

### Piston interactivity
Waystones cannot be pushed by pistons.