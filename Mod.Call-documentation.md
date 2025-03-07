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

Arguments: (int) itemType, (Func<Player, bool>) maxCondition

Description: Registers a permanent buff item for this mod, with a given "maxCondition". If maxCondition returns true, then the "You can't consume any more of this item" text will display on the item's tooltip.

Returns: true