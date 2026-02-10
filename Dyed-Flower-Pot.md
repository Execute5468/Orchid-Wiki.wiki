&nbsp;&nbsp;&nbsp;&nbsp;<sup><i>Main article: [Flower Pot](https://minecraft.wiki/w/Flower_Pot)</i></sup> <br>
A **dyed flower pot** is a decorative block that can contain flowers, bamboo, saplings, cacti, mushrooms, fungi, and other small plants. They function identically to their undyed variant.

<table>
    <th width="308px" colspan="2">Dyed Flower Pot</th>
    <tbody>
        <tr>
            <td colspan="2"> 
                <div align="center"> 
                    <img width="150" height="150" alt="flower-pots" src="https://github.com/user-attachments/assets/9b56e3be-0adf-4bb4-9db1-17c01461e09c" /> <br>
                    <img alt="flower-pot-items" src="https://github.com/user-attachments/assets/26318aaf-c969-4225-a299-003a5c0f22cf" /> <br>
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
            <td> Any tool </td>
        </tr>
        <tr>
            <td> Blast resistance </td>
            <td> 0 </td>
        </tr>
        <tr>
            <td> Hardness </td>
            <td> 0 </td>
        </tr>
        <tr>
            <td> Luminous </td>
            <td> No </td>
        </tr>
        <tr>
            <td> Transparent </td>
            <td> Yes </td>
        </tr>
        <tr>
            <td> Waterloggable </td>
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
### Crafting
Dyed flower pots can be crafted by combining a flower pot with a dye item inside a crafting grid.

## Trivia
- Vanilla flower pots are actually 38 separate blocks with their own block ids. (With one block for each of the 37 items that can be placed inside of a flower pot, and one block dedicated to an empty flower pot)
- Unlike their undyed variant, dyed flower pots are represented by a singular block id per color.
  - The flowers are stored as nbt data inside of non-ticking block entities.
  - Instead of being rendered as a block entity, which would incur a significant performance hit when too many dyed flower pots are present on-screen, the contents of dyed flower pots are rendered as injected models.
    - Essentially, the flower models, which exist apart from the flower pot model, are drawn as if they were a block model within the same stage as the flower pot model itself. This effectively means that dyed flower pots incur no performance deficit over their undyed variant.
    - This injected model rendering is compatible with both the vanilla rendering engine as well as Sodium.