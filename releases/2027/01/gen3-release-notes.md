# Core Gen3 Release 2027.01 (Iolite)
## uc-cdis/arborist

#### Bug Fixes
  - User updateInDb method now matches users case insensitively ([#191](https://github.com/uc-cdis/arborist/pull/191)) 

#### Improvements
  - Slimmed down the dockerfile ([#202](https://github.com/uc-cdis/arborist/pull/202)) 

## uc-cdis/data-portal

#### Bug Fixes
  - fix storybook error ([#1900](https://github.com/uc-cdis/data-portal/pull/1900)) 
  - Fix Insecure TLS Configuration ([#1897](https://github.com/uc-cdis/data-portal/pull/1897)) 

#### Dependency Updates
  - Update to webpack 5 ([#1901](https://github.com/uc-cdis/data-portal/pull/1901)) 
  - update storybook to 10 ([#1901](https://github.com/uc-cdis/data-portal/pull/1901)) 
  - @reactour/tour: "^3.8.0" to fix needing to include overwrites for webpack 
    build ([#1901](https://github.com/uc-cdis/data-portal/pull/1901))
  - node to 24.16.0 ([#1900](https://github.com/uc-cdis/data-portal/pull/1900))
  - docker image to quay.io/cdis/amazonlinux-base:nodejs24-base ([#1900](https://github.com/uc-cdis/data-portal/pull/1900)) 

## uc-cdis/fence

#### New Features
  - Allows admins to revoke api keys through API ([#1391](https://github.com/uc-cdis/fence/pull/1391)) 

#### Bug Fixes
  - Fixes issue where usersync would delete users in arborist that have active 
    policies granted by GA4GH visas if the user did not have usersync granted 
    policies. ([#1411](https://github.com/uc-cdis/fence/pull/1411))
  - Stop fence-visa-update cronjob from attempting to refresh visas for non-RAS 
    users and users without a valid refresh token. ([#1403](https://github.com/uc-cdis/fence/pull/1403)) 
  - Stops retrying for visa refreshes that will always fail. ([#1403](https://github.com/uc-cdis/fence/pull/1403)) 
  - Fix issue where usernames are returned from expired passports in cache, 
    skipping passport sync for a provided non-expired passport. ([#1404](https://github.com/uc-cdis/fence/pull/1404)) 

#### Improvements
  - entire .git history no longer included in images unnecessarily ([#1408](https://github.com/uc-cdis/fence/pull/1408)) 
  - CI updated to support new workflow ([#1408](https://github.com/uc-cdis/fence/pull/1408)) 
  - Change Combined Resource log to debug in fence-visa-update log ([#1407](https://github.com/uc-cdis/fence/pull/1407)) 
  - Bump fence version ([#1405](https://github.com/uc-cdis/fence/pull/1405))
  - Drastically improves performance of the fence-visa-update cronjob by only 
    refreshing visas for users it can refresh visas for. ([#1403](https://github.com/uc-cdis/fence/pull/1403)) 

## uc-cdis/gen3-workflow

#### New Features
  - Enables Gen3Workflow in the CI integration test environment. ([#210](https://github.com/uc-cdis/gen3-workflow/pull/210)) 
  - Secret-looking values in the get and list task responses are replaced with 
    `[REDACTED]`, detected by value rather than by field name. ([#206](https://github.com/uc-cdis/gen3-workflow/pull/206)) 
  - Task bodies written to gen3-workflow's own logs are redacted the same way. 
    ([#206](https://github.com/uc-cdis/gen3-workflow/pull/206))
  - Tag new and existing AWS resources with the bucket name, the user ID, the 
    gen3 service (gen3-workflow), the hostname and if relevant, the actor. This 
    facilitates cost tracking and breakdown. ([#207](https://github.com/uc-cdis/gen3-workflow/pull/207)) 
  - Support updating existing S3Files file systems and caching existing file 
    systems. ([#207](https://github.com/uc-cdis/gen3-workflow/pull/207))

#### Breaking Changes
  - `GET /ga4gh/tes/v1/tasks` and `GET /ga4gh/tes/v1/tasks/{id}` no longer 
    return secret-looking values; clients that read credentials or presigned 
    URLs back out of a task response will see `[REDACTED]` in their place. 
    ([#206](https://github.com/uc-cdis/gen3-workflow/pull/206))

#### Bug Fixes
  - S3 "list buckets" requests no longer fail client-side with a missing 
    `CreationDate` key. ([#214](https://github.com/uc-cdis/gen3-workflow/pull/214)) 

#### Improvements
  - Updating Dockerfile to company standards. ([#211](https://github.com/uc-cdis/gen3-workflow/pull/211)) 
  - Gracefully handle concurrent request errors when updating AWS resource tags 
    ([#211](https://github.com/uc-cdis/gen3-workflow/pull/211))

## uc-cdis/guppy

#### Dependency Updates
  - Bumps [cross-spawn](https://github.com/moxystudio/node-cross-spawn) from 
    7.0.6 to 7.1.2. ([#419](https://github.com/uc-cdis/guppy/pull/419))

#### Improvements
  - Updated the Dockerfile to bring it in line with other changes being made. 
    ([#418](https://github.com/uc-cdis/guppy/pull/418))

## uc-cdis/hatchery

#### Improvements
  - Updating Dockerfile to meet new standards. ([#174](https://github.com/uc-cdis/hatchery/pull/174)) 

## uc-cdis/indexd

#### Dependency Updates
  - Flask 2.3.3 -> 3.1.3 ([#468](https://github.com/uc-cdis/indexd/pull/468))

