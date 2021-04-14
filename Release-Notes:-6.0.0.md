# Release 6.0.0

## Overview

Refactored Feeds and Cron classes to be better organised and more maintainable.

Cron class has been split out into individual classes per cron job
Feed processes have now been split out into individual classes per feed type, with a class to get the overall data and a class to process each individual row.

**Note If you've extended the module to customise feeds you WILL need to update your customisations as there have been major changes to the feed process**

## Class changes

### As part of the Cron & Feeds refactor the following classes were removed/renamed/reorganised

**Pureclarity\Core\Model\Cron**

This class was split out into various new classes with individual purposes.

| Method Name | New Location |
| ----------- | ------------ |
| runAllFeeds | \Pureclarity\Core\Cron\RunNightly > execute |
| allFeeds & selectedFeeds | \Pureclarity\Core\Model\Feed\Runner |
| doFeed | Moved to \Pureclarity\Core\Model\Feed\Runner and refactored to run different types of feed from their own classes |
| scheduleSelectedFeeds | \Pureclarity\Core\Model\Feed\Requester > execute |
| reindexData | \Pureclarity\Core\Cron\RunDeltas > execute. With delta processing code moved to classes in \Pureclarity\Core\Model\Delta namespace, organised by delta type. |
| logFeedQueue & removeFeedQueue | \Pureclarity\Core\Model\Feed\State\Running |
| resetFeedError | \Pureclarity\Core\Model\Feed\State\Error |
| setBannerStatus | \Pureclarity\Core\Model\Dashboard\Banner |

**Pureclarity\Core\Model\Feed**

This class was split out into the various feed types.

| Method Name | New Location |
| ----------- | ------------ |
| sendProducts | Removed in favour of new feed running process in \Pureclarity\Core\Model\Feed\Runner > sendFeed |
| sendOrders | Split out into \Pureclarity\Core\Model\Feed\Type\Order\FeedData & \Pureclarity\Core\Model\Feed\Type\Order\RowData |
| sendCategories | Split out into \Pureclarity\Core\Model\Feed\Type\Category\FeedData & \Pureclarity\Core\Model\Feed\Type\Category\RowData |
| sendBrands | Split out into \Pureclarity\Core\Model\Feed\Type\Brand\FeedData & \Pureclarity\Core\Model\Feed\Type\Brand\RowData |
| sendUsers | Split out into \Pureclarity\Core\Model\Feed\Type\User\FeedData & \Pureclarity\Core\Model\Feed\Type\User\RowData |

**Pureclarity\Core\Model\ProductExport**

This class was split out into more specific classes, with a seperate class for getting overall feed data and one to process individual product data. Different types of data processing for the product was also split out into relevant classes e.g. Stock / Categories / Images / Prices etc (see classes under \Pureclarity\Core\Model\Feed\Type\Product\RowDataHandler\ for more information). 

| Method Name | New Location |
| ----------- | ------------ |
| init | method removed. Data for currencies, brands and attributes is loaded when needed by the relevant  \Pureclarity\Core\Model\Feed\Type\Product\RowDataHandler\ class |
| getFullProductFeed | Data collection building moved to \Pureclarity\Core\Model\Feed\Type\Product\FeedData > buildCollection, with pagination handled in that class too. Individual row processing is called via the \Pureclarity\Core\Model\Feed\Runner class |
| processProduct | \Pureclarity\Core\Model\Feed\Type\Product\RowData > getRowData, with data handling split into various types of product data in \Pureclarity\Core\Model\Feed\Type\Product\RowDataHandler\ namespace |

**Pureclarity\Core\Model\FeedStatus**

Moved to Pureclarity\Core\Model\Feed\Status so it sits correctly with all other feed code.

**Pureclarity\Core\Model\ProductExport\Images**

Pureclarity\Core\Model\Feed\Type\Product\RowDataHandlers\Images so it's part of new product feed handling code

**Pureclarity\Core\Model\ProductExport\PriceHandler**

Renamed to Pureclarity\Core\Model\Feed\Type\Product\RowDataHandlers\Prices so it's part of new product feed handling code

**Pureclarity\Core\Cron\RunScheduled** 

Renamed to Pureclarity\Core\Cron\RunRequested to better reflect it's purpose.

**Pureclarity\Core\Helper\Sftp**

No longer needed, not being used anymore.

**Pureclarity\Core\Helper\Soap**

No longer needed, not being used anymore.

## Issues closed

#110, #111, #112, #113, #114, #115 - Feeds & Deltas now use the PureClarity PHP SDK for data transfer.

#135 - All cron jobs are now in separate files, rather than some being in \Pureclarity\Core\Model\Cron

#137 - removed Pureclarity\Core\Helper\Sftp, as it was not being used

#143 - Feeds overhaul

#144 - Remove filesystem usage for feed request & status, state table is now used for this.

## Issues updated

#120 - Removed all but 2 coding standards warnings.

#130 - Unit test coverage is now at 55% (up from 23%)

#134 - Removed usage of object manager in order feeds

#136 - Pureclarity\Core\Helper\Data has has redundant methods removed

## Impact on customisations

This update moves a common extension point to a new permanent home. If you've ever extended the \Pureclarity\Core\Model\ProductExport class then you will need to make some changes.

If you've added a plugin on afterProcessProduct, this can be moved to be a plugin on \Pureclarity\Core\Model\Feed\Type\Product\RowData, with the function name changed to afterGetRowData

If you've overriden the getFullProductFeed in Pureclarity\Core\Model\ProductExport using a preference to modify the data gathered in the product collection for the feed, you can change this to be an "after" plugin on \Pureclarity\Core\Model\Feed\Type\Product\FeedData > buildCollection, modifying the collection returned.



