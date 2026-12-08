# MageSuite_UiBookmarkCleaner

## Overview

- Module: `MageSuite_UiBookmarkCleaner`
- Namespace: `MageSuite\UiBookmarkCleaner`
- Package: `creativestyle/magesuite-ui-bookmark-cleaner`
- GitLab repo: `magesuite/ui-bookmark-cleaner`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Ui`: `ui_bookmark` collection
  - `Magento_Backend` (not declared): account edit block, admin controllers, auth session

## Summary

Adds a "Reset Bookmarks" split button to the admin "Account Setting" page (System > My Account) that deletes the logged-in admin user's `ui_bookmark` rows, which store admin grid state (columns, filters, views). "Reset Only Current" (default) removes only the current/default grid states; "Reset All" also removes the user's saved custom views.

## Features

### 1. Reset bookmarks button (MGS-4302, IPET-1259)

- Why: broken or stale grid states (e.g. after module or column changes) could only be fixed by deleting `ui_bookmark` rows in the database
- Entry: `Plugin/Backend/Block/System/Account/Edit/ResetBookmarksButton.php`, `beforeSetLayout` on `Magento\Backend\Block\System\Account\Edit`, registered in global `etc/di.xml` without sortOrder; button class `Block/Widget/Button/SecondarySplitButton.php` (swaps `primary` for `secondary` CSS)
- Controllers: admin route `bookmark` (`etc/adminhtml/routes.xml`) -> `Controller/Adminhtml/Reset/Current.php` (`bookmark/reset/current`), `Controller/Adminhtml/Reset/All.php` (`bookmark/reset/all`); both redirect to `admin/system_account/index` (HAAR-3628)
- DB: deletes from `ui_bookmark` via `Service/UiBookmarkCleaner.php`
- Logic:
  - always filtered by the session admin's `user_id`
  - "current": deletes rows with `identifier` in (`current`, `default`) OR `current = 1`; saved custom views that are not active stay
  - "all": deletes every row of the user
- Gotchas:
  - the buttons use `deleteConfirm(message, url)` without data, so the reset is a GET request, and both controllers implement `HttpGetActionInterface`; only the admin URL secret key protects it from CSRF
  - controllers do not override `ADMIN_RESOURCE`, so the default `Magento_Backend::admin` applies; they only touch the caller's own bookmarks
  - errors are caught as `\Exception` and not logged; the "all" error message says "resetting Search Grid"

## Known inaccuracies

- `etc/module.xml` sequences only `Magento_Ui`; `Magento_Backend` is used but not declared
- no `i18n/` directory, the button and message strings are not translated
- `etc/changelog.xml` ends at 1.1.1; IPET-1259 and HAAR-3628 are not listed

## Tests

- `Test/Integration/Service/UiBookmarkCleanerTest.php`: "all" removes only the given user's rows, "current" keeps the saved non-active view; fixtures `Test/_files/ui_bookmarks.php` (deletes existing bookmarks of the fixture users first, LED-2648) and `admin_users.php`
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-ui-bookmark-cleaner/Test/` (run as in `mgs-cli`)
- Not covered: plugin and controllers
