## Getting started

As of version 1.5.0, you can assign data to items so that they can be used as fishing rod accessories (bobbers, hooks, lines) through datapacks. This could be useful for mod or modpack creators who want to create more fishing rod customization options for players.

---

## Creating a bobber

### Item model
The easiest way to add a bobber is to give it an item model that matches one of tide's existing bobber item models. For example, if making a bobber with a basic box-shaped model (like the existing colored stripe ones), you'll want to use the [`tide:item/fishing_bobber`](https://github.com/Lightning-64/Tide/blob/main/common/src/main/resources/assets/tide/models/item/fishing_bobber.json) model. By default, Tide directly renders the bobber's item model on top of the fishing hook, so if the model matches the scale and positioning of the default bobber items, it should render correctly when used. Alternatively, you can copy the default [`tide:item/fishing_bobber`](https://github.com/Lightning-64/Tide/blob/main/common/src/main/resources/assets/tide/models/item/fishing_bobber.json) model and build off of it to create your own model.

### Translation key
Another thing to keep in mind is that in addition to the bobber's regular item ID, Tide displays a shortened version of the bobber's name in the tooltip of a fishing rod item. This text is a separate translation key that will need to be filled out in a lang file, either in a resource pack or a mod's assets files. The key will be called `accessory.item.(namespace).(item_id)`, and should be assigned to a shortened version of the bobber's name. Here's an example using Tide's Red Fishing Bobber:

> en_us.json
>
> _Original item name:_
> ```
> "item.tide.red_fishing_bobber": "Red Fishing Bobber"
> ```
>
> _Additional shortened name:_
> ```
> "accessory.item.tide.red_fishing_bobber": "Red Bobber"
> ```

### Adding the item as a bobber
Let's say you have an item called `namespace:test_fishing_bobber`. All you have to do to assign this item as a bobber is to give it the `bobbers` tag. This can be done by creating a file named `bobbers.json` in the `data/tide/tags/item/` path in your datapack, and adding the item to it like this:

> data/tide/tags/item/bobbers.json
> ```
> {
>   "values": [
>     "namespace:test_fishing_bobber"
>   ]
> }
> ```

## Creating a hook

### Hook entity texture
Creating a fishing hook is similar to creating a bobber, but the item model doesn't matter. All you need to do differently is to add a texture that will be displayed on the fishing hook entity. This file will need to be placed in `assets/tide/textures/entity/fishing_hook/your_item_name.png`. To create the texture, copy [this texture](https://github.com/Lightning-64/Tide/blob/main/common/src/main/resources/assets/tide/textures/entity/fishing_hook/lavaproof_fishing_hook.png) of the lavaproof fishing hook as a guide.

### Translation key
See the bobber translation key guide.

### Adding the item as a bobber
Let's say you have an item called `namespace:test_fishing_hook`. Just like for bobbers, all you have to do to assign this item as a hook is to give it the `hooks` tag. This can be done by creating a file named `hooks.json` in the `data/tide/tags/item/` path in your datapack, and adding the item to it like this:

> data/tide/tags/item/hooks.json
> ```
> {
>   "values": [
>     "namespace:test_fishing_hook"
>   ]
> }
> ```

## Creating a bobber
_Work in progress_

## Custom accessory data
_Work in progress_