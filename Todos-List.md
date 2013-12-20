### Current task
- preparation of the latest big commit before the "official" 0.8.9 release
- _answer to the last late PMs / questions on the Magento Connect (there is still quite a bit)_ (**paused until the next release on the Magento Connect**)

### Upcoming tasks
- fix for Web Services grids (some seem to still be affected by the `RID` registry bug) __*__
- small review of product reviews grid editor (changing state seems to not be completely working: summary is not updated) __*__
- some refactoring in the admin configuration __*__
- small review of products grid editor (for boolean fields, eg)
- check what's possible to do for spaces between elements, that aren't displayed anymore when grids are reloaded via Ajax
- check "Date + Time" column renderer, that seems to filter on time by default whereas it should not

### Upcoming features
- new customization options for each grid (pinnable actions block, custom pagination values, etc.) __*__
- alternative to `eval()` (should not be required at all anymore while remaining available) __*__
- above customization options per grid
- if possible, apply custom columns from the base sales grids (invoices, shipments, creditmemos) to their order view versions
- new custom columns for sales grids (tracking number, etc.) 
- orders stats columns for products grid
- advanced filters for text columns

### Ideas
- provide a simple system to allow adding mass-actions (blocks) to any grid
- provide a simple system to allow applying grid types to some other grids than the ones that are currently "hard-coded" in their `isAppliableToGrid()` definition (_potential problems with backwards compatibility_)

### Big features (hopefully coming later, but will require more development)
- profiles system
- editable custom columns (= editable quantity fields)

### Big tasks
- clean-up indentation and trailing spaces
- code refactoring, especially for the oldest parts of the code which date of more than 2 years ago (my coding style and specific Magento practices have changed so much since then)
- more code refactoring for the editor too

__*__ Steps before the next release on the Magento Connect