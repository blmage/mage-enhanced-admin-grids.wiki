### Current task
- answer to the last late PMs / questions on the Magento Connect (there is still quite a bit) **(paused until next release)**
- push the 0.8.9 version to the Magento Connect

### Upcoming tasks
- fix for Web Services grids (some seem to still be affected by the `RID` registry bug)
- small review of product reviews grid editor (changing state seems to not be completely working: summary is not updated)
- small review of products grid editor (for boolean fields, eg)
- check what's possible to do for spaces between elements, that aren't displayed anymore when grids are reloaded via Ajax
- check "Date + Time" column renderer, that seems to filter on time by default whereas it should not

### Upcoming features
- customization options at grid-level
- review and refine permissions ("Manage Custom Grids" is way too monolithic)
- if possible, apply custom columns from the base sales grids (invoices, shipments, creditmemos) to their order view versions
- new custom columns for sales grids (tracking number, etc.) 
- orders stats columns for products grid
- advanced filters for text columns

### Ideas
- provide a simple system to allow adding mass-actions (blocks) to any grid
- provide a simple system to allow applying grid types to some other grids than the ones that are currently "hard-coded" in their `isAppliableToGrid()` definition (_potential problems with backwards compatibility_)

### Big features (hopefully coming later, but will require more development)
- profiles system **(started while waiting for the next release)**
- editable custom columns (= editable quantity fields)
- documentation :) _(any help is more than welcome on this one)_

### Big tasks
- clean-up indentation and trailing spaces
- code refactoring, especially for the oldest parts of the code which date of more than 2 years ago (my coding style and specific Magento practices have changed so much since then)
- more code refactoring for the editor too (at least move it in a dedicated class)