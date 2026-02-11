The ****waystone**** is a block that allows for the player to instantly teleport. It will only work if fueled by eyes of ender.


<table>
    <th width="308px" colspan="2">Waystone</th>
    <tbody>
        <tr>
            <td colspan="2"> 
                <div align="center"> 
                    <img width="150" height="150" alt="waystone" src="https://github.com/user-attachments/assets/6b670daf-1f0d-4fcf-bbed-cdc26f921fd9" /> <br>
                </div> 
            </td>
        </tr>
        <tr>
            <td width="80px"> Renewable </td>
            <td> No </td>
        </tr>
        <tr>
            <td> Stackable </td>
            <td> Yes (64) </td>
        </tr>
        <tr>
            <td> Tool </td>
            <td> <img width="32" height = "32" alt="pickaxe" src="https://minecraft.wiki/images/Wooden_Pickaxe_JE3_BE3.png?fa797" /> </td>
        </tr>
        <tr>
            <td> Blast resistance </td>
            <td> 1,200 </td>
        </tr>
        <tr>
            <td> Hardness </td>
            <td> 50 </td>
        </tr>
        <tr>
            <td> Liminous </td>
            <td width="120px">
                    <b> Charge 1, 2, 3, 4:</b> Yes (3, 7, 11, 15) <br> 
                    <b> Not Charged:</b> No
            </td>
        </tr>
        <tr>
            <td> Transparent </td>
            <td> No </td>
        </tr>
        <tr>
            <td> Flammable </td>
            <td> No </td>
        </tr>
        <tr>
            <td> Catches fire from lava </td>
            <td> No </td>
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
When placed, a waystone has no (zero) charge. `Using` an eye of ender on it increases the charge by 1 up to 4 charges. At 1 charge, the waystone emits a light level of 3. Each charge increases the light level by 4 for a maximum of 15.<br><br>
A dispenser filled with eyes of ender can also be used to charge a waystone if it is below maximum charge.

### Compass binding
`Using` a compass on a waystone will bind the compass to that waystone, and will turn the compass into a waystone compass. <br><br>
Waystone compasses point towards their respective waystones, and show the coordinates of the waystone in their tooltip. They look visually identical to their regular counterpart, save for the enchantment glint. Unlike a standard compass, waystone compasses do not stack.

### Compass unbinding
`Using` a waystone compass with [Alt Cursor](https://github.com/Execute5468/Orchid-Wiki/wiki/Alt-Cursor) enabled on the waystone that it is bound to will unbind the compass. Alternatively, breaking the waystone will automatically unbind all waystone compasses stored within a player's inventory.

### Teleporting
`Using` a waystone compass on any charged waystone that it is not bound to will consume one charge from the waystone and teleport the player to the waystone that the compass is bound to. The position that the player is teleported to is determined with the same algorithm as the [respawn anchor](https://minecraft.wiki/w/Respawn_Anchor). If no valid position exists, the teleportation will fail and will play an audible fail sound, consuming no charge. Upon a successful `use` of the waystone, a 10 second cooldown will be applied to all compasses held by the player, temporaily disabling its use for teleportation.

### Totem recovery
`Using` a [recovery compass](https://minecraft.wiki/w/Recovery_Compass) on a fully charged waystone will teleport the player's totem of holding to the waystone, consuming all 4 charges. If the player does not have an active totem, the waystone is not fully charged, or the 2 blocks directly above the waystone are obstructed, the recovery will fail, playing an audible fail sound. Upon successful recovery, a 10 second cooldown will be applied to all waystone compasses held by the player, temporarily disabling its use for totem recovery.

### Redstone
#### Comparator Interactivity
A waystone with 1 charge provides a [comparator](https://minecraft.wiki/w/Comparator) output of 3. Each charge increases the signal strength by 4 for a maximum of 15.

#### Piston interactivity
Waystones cannot be pushed by pistons.