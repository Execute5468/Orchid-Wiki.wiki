**Trowel** is a tool used to randomly place blocks from the hotbar.

<table align="center">
    <th width="308px" colspan="2">Trowel</th>
    <tbody>
        <tr>
            <td colspan="2"> <div align="center"> <img width="160" height="160" alt="trowel" src="https://github.com/user-attachments/assets/f846833a-0d1f-417c-bed4-6d2efa8c991e" /> </div> </td>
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
### Crafting
Trowels are crafted using 1 stick and 1 copper ingot.


## Usage
### Placing
When `used` on any surface, the trowel attempts to randomly pick a block from the player's hotbar that can be `placed` in that specific context.<br><br>
The trowel will iterate over every slot in the hotbar for blocks elligible to be `placed` in the provided context and will add all elligible blocks to a list. From this list, it will pick a random item stack to `place`. This randomness is positional, meaning that `placing` an item at the same position, in the same context will always `place` a block from the same elligible hotbar slot.

### Repairing
#### Combining
2x Damaged ****Trowels**** can be combined in a crafting grid or a grindstone. Upon doing so, the durability of the two trowels is added together, plus an extra 5% of durability.

#### Anvil repair
A trowel can be combined with another trowel in an anvil, preserving the enchantments of both.

### Enchantments
Trowels cannot be enchanted on the enchanting table, but on an anvil it can receive the following enchantments:
|Name|Description|Max level|Method|Weight|
| :------ | :------ | :------ | :------ | :------ |
|Unbreaking|Grants a chance to negate durability consumption.|III|Anvil|5|
|Mending|Repairs the trowel when obtaining experience|I|Anvil|2|
|Curse of Vanishing|The trowel vanishes on death and does not drop as an item|I|Anvil|1|