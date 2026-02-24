### These are hidden settings that are not exposed but you might need (or want) to set or change.

- **IGNORE_DISK_SPACE** = (**False**) Ignores any disk space checks for installing Engines, 
- **CUSTOM_ASSET_SUBDIRECTORY** = (**none**) Allows you to download any asset packs into a subdirectory under the project **Content** directory.
- **ALLOW_BARE_VAULT** = (**False**) Allows a Vault directory to be bare except for the epic manifest, normally these are ignored.
- **SKIP_SAVING_VAULT_JSON** = (**False**) Skips the saving of the `vault.json` files in each of the vault directories for faster scanning.
- **UM_ENABLED** = (**False**) Skips using UnrealMarketplace for Assets as all UM assets should already be on FAB.  (New feature in v1.01)
- **IGNORE_LINUX_ENGINE_CACHE** = (**False**) When enabled, it will ignore the internal cache for Linux Unreal Downloads, this is here in case the cache system breaks, which shouldn't happen -- but here for diagnostic purposes -- (added in v1.02)


To see what these values are you can do:
`asset-manager-studio GET <setting>`

If the setting is missing, then it defaults to the (**Value**)

To change the value you can do:
`asset-manager-studio SET <setting> <value>`