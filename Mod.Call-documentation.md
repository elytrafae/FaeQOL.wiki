## RegisterKeyType

Aliases: RegisterKey

Arguments: (int) keyType (must be an item type!)

Description: Registers a key. All this does is that said item type will be placeable inside a Keychain

Returns: true


## GetKeyFromKeychains

Aliases: GetKeyStackFromKeychains

Arguments: (Player) player, (int or Item) keyType (the int must be an item type!)

Description: Looks for the given keyType inside all of the given player's keychains, and returns the first match, or `null` if none were found

Returns: Item or `null`


## RegisterPermanentBuff

Arguments: (int) itemType, (Func<Player, bool> OR Func<Player, Item, bool>) maxCondition

Description: Registers a permanent buff item for this mod, with a given "maxCondition". If maxCondition returns true, then the "You can't consume any more of this item" text will display on the item's tooltip.

Returns: true


## RegisterBuffThatShouldStayOnForever

Aliases: RegisterFurnitureBuff

Arguments: (int) buffType

Description: Registers a buff that should stay on a player regardless of dying or logging in/out.

Returns: true


## CreateOath

Aliases: CreateClassOath

Arguments: (Mod) otherMod, (DamageClass) dmgClass, (string) itemNameWithoutOath, (Color) color, (Tuple<int, int>[]) itemsToGive

Description: Registers and creates a class oath item. otherMod should be your mod, itemNameWithoutOath should be the desired internal name, without the "Oath" suffix (ex: "AscendedDamage" -> "AscendedDamageOath"), color will be the color of the writing on the item, and itemsToGive is the list of items to be given to the player when the item is crafted, with the first value of the tuple being the itemType, and the second one the quantity.

Returns: FilledOath (ModItem)


## RegisterTorchGodTorch

Arguments: (int) itemType

Description: Registers a torch that affects torch luck (will be turned into a regular torch upon pickup if the player so chooses)

Returns: true


## RegisterTorchGodCampfire

Arguments: (int) itemType

Description: Registers a campfire that is transformed into by Torch God's Favor (will be turned into a regular campfire upon pickup if the player so chooses)

Returns: true