A ****copper hopper**** is a low-capacity storage block that can be used to filter and collect item entities or items from containers, as well as to transfer them into other containers. A copper hopper can be locked with redstone power to stop it from moving items in or out of itself.

<table>
    <th width="308px" colspan="2">Copper Hopper</th>
    <tbody>
        <tr>
            <td colspan="2"> 
                <div align="center"> 
                    <img width="150" height="150" alt="copper-hopper-block" src="https://github.com/user-attachments/assets/7bda2695-83c2-4935-ac8f-a80dc9d30433" /> <br>
                    <img width="36" height="36" alt="copper-hopper-item" src="https://github.com/user-attachments/assets/6dde3819-98d2-4985-b5e0-643423cb2c53" />
                </div> 
            </td>
        </tr>
        <tr>
            <td width="80px"> Renewable </td>
            <td> Yes </td>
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
            <td> 4.8 </td>
        </tr>
        <tr>
            <td> Hardness </td>
            <td> 3 </td>
        </tr>
        <tr>
            <td> Liminous </td>
            <td> No </td>
        </tr>
        <tr>
            <td> Transparent </td>
            <td> Yes </td>
        </tr>
        <tr>
            <td> Flammable </td>
            <td> Yes </td>
        </tr>
        <tr>
            <td> Catches fire from lava </td>
            <td> No </td>
        </tr>
    </tbody>
</table>

## Obtaining
### Crafting
A copper hopper can be crafted from a wooden chest, a copper grate, and 5 copper ingots.

## Usage
&nbsp;&nbsp;&nbsp;&nbsp;<sup>*See also: [Hopper](https://minecraft.wiki/w/Hopper) on Minecraft Wiki* </sup> <br>
Copper Hoppers have very similar functionality to regular hoppers with the exception of its filtering capability and its usage as a crafting ingredient. <br><br>
Unlike most blocks made of copper, copper hoppers cannot be waxed and do not oxidize.
### Crafting Ingredient
A Copper Hopper can be combined with minecart to craft a Minecart with Copper Hopper.
### Redstone Component
Copper Hoppers have 5 inventory slots. Four of which are "filter slots", with the fifth is a "passthrough slot".
#### Item extraction
When **pulling** or **collecting** items, if there exists that type of item, regardless of data components, inside of the filter slots, and there exists a slot among them where the item can be inserted, the copper hopper will insert the item into the first available slot. If the type of item does not exist in the filter slots, the copper hopper will attempt to insert it into the passthrough slot. If it is unable to insert the item, it will attempt to insert the next avaiable item if one exists. If it succeeds, it will enter an 8-game tick cooldown (0.4 seconds, barring lag), just like the regular hopper.<br><br>

#### Interactions with other hoppers
Regular hoppers can only extract items from the passthrough slot of a copper hopper. Copper hoppers can extract items from any slot of the copper hopper directly above them, but will always leave behind one item of that type within the filter slots (i.e: If there exists 4 stacks of the same item in the filter slots, the copper hopper beneath will extract all 4 stacks, save for a single item in the first slot. If there exists stacks of 2 types of items, then one of each type of item will always be left over). Copper hoppers will always extract every last item out of the passthrough slot of the copper hopper above them. Copper hoppers apply the same rules for inserting items into its own inventory, regardless of the type of container it has extracted the item from.<br><br>

A hopper or copper hopper can only insert items into the passthrough slot of another copper hopper, regardless of whether or not such an item exists in the filter slot of the targetted copper hoppper. 

#### Item insertion
Much like extracting items from a copper hopper, copper hoppers will always leave behind one of each type of item in its filter slots. A copper hopper will never attempt to insert an item from its passthrough slots.