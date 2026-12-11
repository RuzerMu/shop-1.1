# GoldShop Plugin (Paper 26.2)

Custom GUI shop plugin (45-slot GUI, up to 10 items) + 3-row personal `/backpack` with automatic **1 Gold Block = 9 Gold Ingots** conversion.

## Commands
- `/shop` — Open the Gold Shop GUI
- `/backpack` (or `/bp`) — Open your 3-row (27-slot) personal backpack
- `/shop add <name> <price>` — (OP) Hold an item in hand to add it to the shop (max 10 items)
- `/shop setprice <name> <new_price>` — (OP) Edit an item's price
- `/shop remove <name>` — (OP) Remove an item from the shop
- `/shop reload` — (OP) Reload `config.yml` and `backpacks.yml`

## Backpack & Shop Integration
- Gold stored in your `/backpack` counts toward your Shop balance.
- **Click** an item in `/shop` to buy into your Inventory (automatically goes to `/backpack` if Inventory is full).
- **Shift + Click** an item in `/shop` to buy directly into your `/backpack`.

## Build
```bash
mvn -B package
```
