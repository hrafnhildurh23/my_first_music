# My First Music

A music database built with vanilla Drupal 11 (drupal/recommended-project, not Drupal CMS), running on DDEV.

## Setup
    git clone <repository-url>
    cd my_first_music
    ddev start
    ddev composer install
    ddev import-db --file=database/db.sql.gz
    ddev launch

Images (web/sites/default/files) are not in git. Unzip the shared files.zip into web/sites/default/ so the folder becomes web/sites/default/files.

## Test users (switch between them with Masquerade)
| Username | Password | Role |
|---|---|---|
| editor | Coffeebean12345 | Content editor |
| writer | CarrotCake12345 | Content writer |
| Hilmar | DrupalViking12345 | Authenticated user |

## Main modules
- Core: Media, Media Library, Content Moderation, Workflows, Layout Builder, Language, Interface/Content/Configuration Translation
- Contrib: Masquerade, Search API (Database backend), Search API Autocomplete, Blocache, Module Filter
- Theme: Solo (contrib), customised through its theme settings

## Notes
- Blocache uses the development release 2.0.x-dev, because the stable release does not support Drupal 11.
- The alphabetical glossary on each list (Artists, Albums, Publishers, Songs) is an Attachment that shows the full A–Z, while the page display filters by the first letter of the title.
- The advertisement blocks use random sorting with Views caching set to None.
- Settings are split into settings.php, settings.local.php and local.development.services.yml, following the course instructions.
