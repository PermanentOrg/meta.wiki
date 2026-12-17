# 2026

## December 17, 2026
**Process**
- Bump vite, @angular-devkit/build-angular and @angular/build

 **New Features**
- Site banner announcing the change to how dates work, linking to "Dates: what's changing" (behind the `edtf-date` flag; shows through Jan
  31)

## December 16, 2026
**Process**
  - Original files are written to S3 once instead of twice; the content type is now set when the record is registered. The second write could change a large file's ETag mid-download and make Archivematica fail to fetch it
  - Location precision accepts combined values (for example approximate and uncertain) in back-end and stela
  - Stela records include `supportedFileType` and `thumbnailUrls.supported`, so clients can tell whether a file should get an access copy and thumbnail
  - Stela sets a record's `thumbStatus` to ok when it attaches the thumbnail, so clients that read that field know the thumbnail is ready
  - The archive table has `thumbnail256` and `thumbnail256cloudpath` columns, ahead of retiring legacy thumbnail generation
  - web-app loads the archive root through stela (`getWithChildren`); the old `getRoot` call is gone
  - Stela lambda images rebuilt
  - Dependency updates in stela and notification-service

**New Features**
  - Dates with no timezone show "UTC" instead of a blank zone in the file list, sidebar and full-screen editor (behind the `edtf-date` flag, not yet visible to members)
  - Saved coordinates display in decimal degrees with N/S/E/W (not yet visible to members: the new location sidebar hasn't shipped)

**Bug Fixes**
  - Dates edited through the older API are saved in the item's timezone, falling back to Central Time with daylight saving instead of UTC
  - Reloading a record opened from an unlisted share link keeps it open instead of saying the file can't be found (behind the `unlisted-share` flag)
  - The web app stops checking every 3 seconds for thumbnails that stela reports as failed

## December 8, 2026
**Process**
- Stela's Kubernetes clusters updated to 1.35
- The older back-end endpoints (record/update, folder/update, folder/post) keep `displayTime` in step with `displayDt`, so date edits from older app versions carry over once `displayTime` goes live
- Records from the v2 API include `processingRetryAttempts`, groundwork for retrying processing in the web app
- Dependency updates in back-end and web-app

## December 3, 2026
**Process**
- S3 lifecycle rules on the production buckets: old file versions expire after 30 days, incomplete multipart uploads are aborted after 7 days and stale delete markers are removed
- Stela API documentation corrections on permission enforcement
- Dependency updates in web-app, upload-service, notification-service, sftp-service and stela

**New Features**
- The download menu shows each format with its icon and file extension, says when more formats are still processing, and opens over the sidebar instead of pushing it down
- Approximate and uncertain dates show as "c. 1985" and "1985 ?" in the file list (behind the `edtf-date` flag, not yet visible to members)
- Items that only have the older date field now show it in the file list, public archive list and date editors; the clear-date buttons are hidden for now (behind the `edtf-date` flag, not yet visible to members)

**Bug Fixes**
- Copying a record into, uploading to, or creating a folder in another archive's Public folder now makes that archive public; before, its public pages went to an error page. Removing its last public item updates it too, and records copied within another archive get that archive's numbering
- Folder and record locations can be removed
- Saving a date or timezone no longer gives records and folders an empty location

## November 19, 2026
**Process**
- Rebuilt server images to pick up the PHP 8.3.37 security release
- S3 lifecycle rules on the dev and staging buckets: incomplete multipart uploads are aborted after 7 days and stale delete markers are removed; dev also expires old file versions after 1 day
- Stela sends events as soon as they're saved instead of waiting for the once-a-minute cron, which completes the faster-thumbnails work started on November 12
- Admin endpoint in stela to move older files to paths Archivematica can process, so they can be reprocessed
- web-app uses one shared check for folder types across the old and new back ends
- Add more scss linting to web-app
- Dependency updates in web-app, stela and notification-service

**New Features**
- Files that don't have a thumbnail yet show a file-type tile (image, video, audio, document, zip or generic file) in the file list instead of a blank square, and switch to the thumbnail when it's ready
 - In list view, a file whose viewable copy is still being made shows "Stored • Processing..." under its name, or "Couldn't convert" if it failed; the status updates without a refresh

**Bug Fixes**
- Requests with an expired or invalid login token now get an "unauthorized" response instead of being treated as logged out

## November 12, 2026
**Process**
- Add more scss linting to web-app; remove redundant vendor-prefixed and deprecated CSS
- Dependency updates in web-app

**New Features**
- Dates in the file list and sidebar show their time zone (behind the `edtf-date` flag, not yet visible to members)
- New thumbnail generator lambda in stela, for faster thumbnails without idle PHP workers; follow-up work to publish events faster is needed before thumbnail generation is truly fast
- Download options are labelled by file format ("Original", "Access copy"), and match between the toolbar and the download button; the sidebar names the original's file type instead of "unknown"

**Bug Fixes**
- Members whose account email is capitalized differently from their login email can log in and load folders again
- Copying a record gives the copy its own location, so editing one no longer changes the other; editing a location shared by several records no longer changes the rest
- Individual location fields can now be cleared
- The share dialog scrolls when it's taller than the window
- The loading spinner's two arcs are the right size again

## November 5, 2026
**Process**
- PRs now fail CI if any commit lacks a Jira key (all main-deploy repos and stela)
- Dependabot auto-merges now go through an app, so builds run after them
- Upgrade web-app to Node 26
- Add more scss linting to web-app; remove unused browserslist config
- Dependency updates in web-app, back-end, upload-service, notification-service, sftp-service and stela

**New Features**
- Archive managers can now share items and create share links, not just owners
- In the file viewer, files that are still processing, failed to process, or can't be previewed now show a placeholder explaining why,
with help links, instead of an empty preview

**Bug Fixes**
- Editing the details of a public record no longer makes it stop loading from its direct link (its public date was being dropped on save)
- Downloaded files are named with the file's download name instead of its file ID

## October 27, 2026
**Process**
- Image builds now clean up old machine images and their snapshots, keeping the three newest per machine
- Limit event_send retries to 3 per event (new `send_attempts` column)
- Add more scss linting to web-app
- Dependency updates in web-app

**New Features**
- Sorting the file list by Name, Type or Date saves right away, with no Save button; the sort arrows stay correct when switching folders
- File list dates now display in EDTF format

**Bug Fixes**
- Videos no longer display "This video is processing" after they finish processing
- Previews show the file's real content when a record has an empty placeholder original alongside the real one

## October 22, 2026
**Process**
- Dependency updates in stela, web-app, sftp-service, archivematica
- Upgrade to Node 26 on our back-end instances
- Add a foreign key constraint to account_allocation.toaccountid
- Add more scss linting to web-app
- Change where request metadata is stored in request objects in stela

**New Features**
- EDTF date editors in the web-app now have a timezone dropdown

## October 21, 2026
**Process**
- Use getWithChildren to refresh the current folder on web (migration to stela)
- Add foreign key to account on account_allocation table
- Dependency updates for notification-service and sftp-service

**New features**
- Show warning for non-US/Canada phone numbers
- Only warn about phone number verification when a phone number has been entered

## October 15, 2026
**Process**
- Update terraform iam-role-for-service-accounts module
- Upgrade dependencies for notification-service, upload-service, web-app
- Install Node from the correct source (needs image build)
- Remove unused apache config files
- Update local certificate
- Use no-reply for automated emails
- Add scss linting
- Update back-end, notification-service, roboterry, sftp-service, stela, upload-service to Node 26
- Migrate filesystem to load folders and records from stela (!)
- Upgrade stela to Typescript 6
- Enforce patch coverage threshold in stela
- Stela pagination: add a tiebreaker to folder/{id}/children sorting so the results come in a predictable order
- Stela access status: support pre-Archivematica records
- Stela pagination: fix rounding error in totalPages returned
- Add POST archives endpoint to stela

**Bugfixes**
- Stop autofilling description in web-app with the wrong information

**New Features**
- Add a request_reprocess event type and trigger Archivematica processing from those events (nothing calls this yet)
- Add a custom redirect to the "Early Ford v8" archive

## October 8, 2026
**Process**
- Enforce patch coverage minimum in web-app, sftp-service
- Dependency updates in web-app, notification-service, upload-service, sftp-service
- Vitest updates are now grouped in sftp-service
- Added a banner to the web app to warn users of scheduled downtime on October 15th

**Bugfixes**
- back-end no longer uses lastInsertId to determine the ID of a newly inserted object (this caused failures when insertions activated triggers that led to further insertions)

## September 24, 2026
**Process**
- Remove QA instructions bot
- Update dependencies for web-app
- Migration: replace navigateMin and navigateLean with getWithChildren
- Soften focus on form controls (e.g. text inputs)

**New features**
- EDTF date and time validation (behind a feature flag)
- EDTF date record viewer (behind a feature flag)
- Add coordinate modal UX (behind a feature flag)
- Add thumbnail and access copy status fields to records (stela only; web-app update in progress)

## September 16, 2026
**Process**
- Dependency upgrades in web-app, sftp, notification-service
- Extract new location sidebar and modal frame components in web-app
- Set location modal width using CSS
- Add distinct IDs to icon text components in web-app

**New Features**
- The stela API's GET /archives/{id}/payer-account-storage endpoint is now documented
- The web-app now validates EDTF date and time inputs (this is part of a larger feature which remains behind a feature flag)

**Bugfixes**
- Intermittent stela authentication failures are fixed
- stela authentication middleware can no longer erroneously call next() twice

## September 10, 2026
**Process**
- Dependency updates for notification-service, sftp-service, stela, upload-service, web-app

## September 2, 2026
**Process**
- Dependency updates in roboterry, stela, notification-service, back-end, upload-service, web-app, sftp-service
- Pin eslint-config-love in all projects that use it
- Archivematica now uses EFS for shared volumes accessed by MCP clients in order to allow horizontal scaling

**Bugfixes**
- It is once again possible to disable mobile MFA

**New Features**
- Add a new modal for adding/editing locations on a record or folder (not yet visible in the UI)
- v2 record and folder endpoints now include pending shares in the record.shares and folder.shares fields if the caller is a Manager or Owner of that item

## August 27, 2026
**Process**
- Temporarily deactivate Archivematica queue throttling for benchmarking purposes
- Update web-app to accept the new shape of access roles in stela

**New Features**
- records and folders returned from the stela API now include the access role of the caller with respect to that object

## August 20, 2026
**Process**
- Hand files to Archivematica for processing more slowly (this is to prevent a backlog from building up in Archivematica rather than in our own queues, which makes it difficult to update Archivematica)
- Added a NOT NULL constraint to access.accessrole

**Bugfixes**
- Updated profile pictures now refresh without a whole page refresh
- Thumbnails now refresh automatically without a whole page refresh
- The "Create Archive" checklist item is now correctly marked off for accounts that have created an archive

**New Features**
- Add a new location editing modal (not yet visible)
- Permanent file format is no longer displayed in the right hand sidebar (this field was misleading)

## August 13, 2026
**Process**
- Dependency updates for notification-service, roboterry, sftp-service, stela, upload-service, web-app
- Create a new "archive_membership" entity type for events
- Ignore major Typescript version updates so we can update manually
- Optimize stela API tests
- Remove redundant terraform "plan" steps in stela deploys

**Bugfixes**
- Skip fetching for shares workspace (since it has no folderid)

**New features**
- New PATCH archive-memberships endpoint in stela
- New GET received shares endpoint in stela
- Fix warning in stela docs
- Remove replay-web feature flag (since it is now turned on in all environments)
- New GET archives endpoint in stela
- New DELETE archive-memberships endpoint in stela

## July 30/August 3, 2026

**Process**
- Switch to ESM modules in stela
- Fix broken @stela/publisher-utils tests and configure CI to run them
- Dependency updates in notification-service, web-app, stela, upload-service, roboterry, sftp-service, back-end
- The account_archive createddt, updateddt, and accessrole columns are no longer nullable
- Added database constraints to prevent a single account from claiming a promo code more than once (this was already enforced in code, but a database constraint is a stronger guarantee)


**Bugfixes**
- Subfolders in the public gallery now open at the top of the folder, rather than at the user's position in the parent folder
- The public archive view now consistently surfaces items' displayDates (where it had previously used uploadDate in some places)

**New Features**
- Added a GET /accounts/me/marketing-tags endpoint in the v2 API
- Added a POST /accounts/me/marketing-tags endpoint in the v2 API
- Added a GET /accounts/me endpoint in the v2 API
- Added a POST /accounts/me/promo-claim endpoint in the v2 API

## July 23, 2026

**Process**
- Add pagination to list endpoints (API improvement)
- Remove deprecated storageGift from ownership transfer
- Remove IPTC metadata extraction from the old pipeline (moving this to Archivematica exclusively)
- Use official design palette colors throughout web-app
- Dependency updates for back-end, stela, web-app
- Use Archivematica thumbnails in web-app
- Show downtime banner in the app for next week's database upgrade

**New features**
- Add timezone to records and folders so the long timezone name shows up correctly for EDTF
-Document new 2030 dashboard endpoints

**Bugfixes**
- Always show preview for share links to fix social card previews

## July 16, 2026
**Process**
- Add color palette variables in web-app (in service of a color palette update that is not yet release)
- Several small inconsistencies in the stela API have been fixed
- stela now uses vitest for its tests

**Bugfixes**
- Location updates work again
- taskrunners and cron instances should now use their large data volumes for all temporary files
- Failed image builds will no longer leave orphaned EC2 instances running
- Items created via SFTP will now always get correctly constructed archiveNbrs

## July 9, 2026
**Process**
- Dependency updates for infrastructure, notification-service, roboterry, sftp-service, stela, upload-service, web-app
- Send SFTP errors to the correct Sentry project
- Update stela and Archivematica kubernetes clusters
- Unpin node version on stela

**New features**
- Use ReplayWeb environments correctly - this clears the way for flipping the feature flag and allowing members to view their web archives on Permanent

## June 24, 2026
**Bugfix**
- Dates in the file list match the dates in the editing side panel

## June 23, 2026

**Process**
- Rename the record.originalfilecreationtime column to record.displaytime
- Dependency updates in upload-service, sftp-service, web-app, back-end, stela
- Pin major versions of @types/node in sftp-service
- Remove legacy available storage update code (this is now handled by a lambda in stela)
- Temporarily pin the stela API's node version to avoid the impacts of https://github.com/nodejs/node/issues/63989


**New Features**
- Include displayTime in record and folder objects returned by the PHP API
- Add EDTF date dropdown and modal components to the web app
- Items sorted by date now use displayTime if available, falling back to displayDT if not
- v2 (stela) record and folder endpoints now support Level 2 EDTF time metadata


**Bugfixes**
- Stela endpoints now accept auth tokens from the SFTP service for all user-authenticated endpoints
- Archivematica metadata processing no longer fails for files with a single MediaInfo track
- Archivematica metadata processing no longer fails for files with a single IPTC Keyword

## June 15, 2026

**Process**
- Update cookies with tighter host rules for ReplayWeb release
- Update dependencies on sftp-service, stela, upload-service, and web-app
- Return the Archivematica thumbnail from the legacy API

**Bugfixes**
- Pin the Amazon Packer plugin to fix our image builds
- Enforce publish permission on upload to public folders
- Allow metadata files with a single MediaInfo track

**New features**
- Delete old file conversion code - the big one, we're going to be using only Archivematica for file conversions starting with this deploy :tada: 
- Remove "Permanent format" from the sidebar (to reduce confusion after the new conversion process goes live)
- Allow download of filenames with non-Latin (e.g. Cyrillic) characters

## June 4, 2026

**Process**
- Dependency updates in upload-service, notification-service, sftp-service, stela, web-app, back-end

**New Features**
- Add a v2 GET /accounts endpoint (currently admin access only)
- Add asynchronous record copy handling to stela

**Bugfixes**
- Subfolders in the public gallery now open at the top of the folder rather than at whatever scroll position the parent folder was at

## May 28, 2026

**Bugfixes**
- Ignore location displayName

**Process**
- Dependency updates for notification-service, stela, upload-service, and web-app

**New Features**
- Edit location through stela

## May 19, 2026

**Bugfixes**
- Archive profile image generation works again
- The v2 (stela) API now supports a plural accounts resource as reflected in the docs
- API docs now correctly reflect that the storage-adjustments resource is plural

**New Features**
- Improvements to the archive switcher UI
- Add a POST /record/{id}/copies endpoint to the v2 API
- Pending share objects in v2 API responses now include the related invite ID

**Process**
- Dependency updates in stela, web-app
- Increase the size of one of the production Archivematica storage service volumes

## May 14, 2026

**Process**
- Dependency updates: notification-service, sftp-service, stela, upload-service, web-app
- Add event sending cronjob to local environment

**Bugfixes**
- Make the record PATCH call correctly return the updated record
- Invitation fixes: correct revocation access check and send an email when resending an invitation to a shared item
- Remove drag when scrolling web-app
- Make recipient email addresses for gifts case-insensitive - fixes bug where a user wouldn't receive a gift if the sender used different casing for their email address than we had stored
- Identify access copy filetypes better and only create them when necessary

## May 7, 2026

**Process**
- Dependency updates in stela, sftp-service, upload-service, notification-service, web-app
- Switch from jest to vitest in sftp-service
- web-app now uses stela's PATCH /folders endpoint for EDTF date updates
- sftp-service now uses node's build-in fetch rather than the node-fetch package.
- sftp-service now uses ESM modules instead of CommonJS
- On staging, Archivematica's sharedDirectory volume is now larger
- sftp-service's dependabot will once again update the uuid package to new major versions

**Bugfixes**
- Thumbnails on restricted share records are once again hidden from those without access to the share

**New Features**
- event sends are now automatically retried
- records and folders returned from stela endpoints with pending shares now include the name of the invited person in the pending share object
- Users can now decide whether archive milestones are presented in chronological or reverse chronological order
- web-app now shows more informative errors for invalid date/time inputs on record and folder metadata
- stela endpoints returning records and folders now include new location metadata fields

## April 30, 2026

**Process**
- Dependency updates: notification-service, stela, web-app
- Point top left logo to new marketing site location
- Add unique constraint to new archivenbrs
- Update login screen image and text
- Add new database function to allow us to create archivenbrs with pure SQL (increment_base36)
- Add files as a possible entity type for events
- Fix location of the app for SFTP

**New features**
- Pass more specific EDTF errors from backend
- Add new IPTC location fields to database (without removing old fields)

## April 24, 2026

**Process**
- Add NewRelic monitoring to our kubernetes clusters
- Dependency updates in web-app, notifications-service, stela
- Add more nodes to the stela test cluster
- Add an is_sent column to our events table
- Fix an issue with deploys caused by our new Lambda subnets
- Fix an issue with deploys caused by updates to the Cloudwatch plugins for an EKS cluster
- Remove the onboarding feature flag


**Bugfixes**
- Moving a folder will now only throw cyclic move errors when the move operation would actually create a cycle
- Fix a permissions bug on folder move operations

## April 7, 2026

**Process**
- Dependency updates in stela, sftp-service, notification-service, web-app, upload-service
- Errors from lambdas are now logged in Sentry
- Avoid over-caching in sftp-service CI processes
- Handle validation errors in middleware in stela

**New Features**
- /records and /folders responses now include pending shares (for callers with sufficient permissions)

**Bugfixes**
- The custom metadata ⋯ menu has been restored

## April 2, 2026

**Process**
- Move staging to app.staging
- Dependency updates for back-end, notification-service, sftp-service, stela, upload-service, web-app
- Stela documentation and env template updates

**Bugfixes**
- Clear onboarding storage upon completion

**New features**
- Add EDTF date parsing service (not user visible yet)
- Add storage purchase webhook to stela (not called yet)
- Use new record PATCH endpoint from web-app (not user visible yet)

## March 19, 2026

**Process**
- A pathway now exists for PHP task-runners to call stela endpoints
- Dependency updates in stela, web-app, notification-service
- Run 10 MCP clients on Archivematica deployments, rather than 4

**Bugfixes**
- POST /events now gracefully handles the situation where the caller IP passed in the headers is not an IP address
- POST /events no longer returns a 400 error if the optional user agent field is an empty string
- Claim pledge endpoints are now idempotent
- record.create events generated from FamilySearch imports no longer fail to send
- Archivematica processing on copied files now starts after both the record and the original file have been copied
- Archivematica now processes the copied file when a file is copied, rather than reprocessing the original
- Copied original files are now all created in the originals directory in S3, regardless of where the file they're a copy of resides
- Hot reloading is now turned off in Archivematica deployments

**New Features**
- It is now possible to re-import an already imported family member from FamilySearch

## March 12, 2026

**Process**
- Add Stripe customerid to our database (in service of closing donations-firebase)
- Stop claiming pledges
- Stela lambda documentation improvements
- Dependency updates: back-end, infrastructure, notification-service, sftp-service, stela, upload-service, web-app
- Increase shutdown timeout for Archivematica's MCP client
- Treat empty strings in optional metadata fields as undefined
- Make upload service use empty string for files in processing
- Fix stela "hotloading" for local dev
- Rename EDTF field to displayTime everywhere
- Consistify thumbnails in web-app

**Bugfixes**
- Fix processing for certain failing tiffs (revert to Ubuntu 22)

**New features**
- Add storage purchases endpoint to stela (not exactly new, but moved here)
- Autocreate QA instructions on web-app PRs
- Return milestone sort order from API

## February 27, 2026
**Bugfixes**
- Fix CSRF mismatch that blocked FamilySearch imports
- Fix FamilySearch logo
- Fix archive switcher spinning

**Process**
- Update web-app and sftp-service dependencies

## February 26, 2026
**Bugfixes**
- Fix a bug in Archivematica that was swallowing error logs
- web-app now refreshes in the expected situations (e.g. record deletion, record movement)

**Process**
- web-app now uses GET /v2/share-links to retrieve share links
- Dependency updates in sftp-service, stela, notification-service, upload-service, web-app

## February 18. 2026
**New features**
- sort by EDTF when available (backend)
- creating account from restricted share link completes share
- Get archive list for a given account in stela
- Add size 256 thumbnails to record API responses
- Trigger Archivematica from local
- Allow filtering records by archive id
- Add editing archives in stela
- Sort by edtf field by default, fall back to existing display time field

**Process**
- Dependency updates for upload-service, web-app, notification-service
- Rotate Internet Archive key (fix that integration)
- Don't let latest Ubuntu use features that our lambdas can't support
- stela: Run tests in parallel with other CI
- Dependency updates: stela
- Reorganize Dockerfiles
- Improve documentation for certain env vars
- Skip old processing pipeline for certain files so we can test Archivematica metadata extraction

## February 12, 2026
**Process**
- Dependency updates: upload service, web-app, notification-service, back-end, stela

**New features**
- Add milestonesortorder to archive table
- Use first page for all PDF thumbnails (not just PDFA)

## February 5/6, 2026
**Process**
- Dependency updates in notification-service, sftp-service, stela, upload-service, web-app
- Update web-app to Angular 21
- Use npm's bootstrap in web-app
- Add root level test, lint, etc. commands to stela
- Add documentation for LLMs helping us work on stela
- Use jest to handle database setup/teardown in stela tests
- Run more CI processes in parallel in stela
- Remove web-app's vendor directory
- Add Cecilia's SSH key to EC2 instances
- Reorganize Dockerfiles in stela
- Use GET /folders/{id}/children to get folder contents
- Make SQL formatting more consistent in stela

**New Features**
- Add a v2 endpoint for getting a single record (GET /records/{id})
- Add EDTF time metadata to folder endpoints
- Add a column representing the lower bound of EDTF time data to record and folder tables to support sorting

**Bugfixes**
- Prevent stela images from expiring too early in ECR
- Increase volume size for dev archivematica so it doesn't run out of space
- Fix archive switching from share links

## January 29, 2026
**Process**
- Update Node version for lambdas
- Update root folder thumbnails synchronously
- Use the same icons everywhere
- Update lodash
- Prevent Archivematica images from expiring
- Pluralize records route
- Docs fix for storage adjustment
- Run web-app build during CI to prevent silent failures

**New features**
- Add web archive support (still behind a feature flag)
- Add EDTF fields to database

## January 15, 2026
**Process**
- Remove jest from web-app (it was unused)
- Remove VSCode-specific configuration from web-app version control
- Remove invalid Angular commands from templates in web-app
- Update Storybook in web-app
- Add a NOT NULL constraint to record.downloadName and folder.downloadName
- web-app tests now use ng-mock
- web-app's index.html has been refactored to be more DRY and not directly include vendor code
- Update EC2 instances to Debian 13

**Bugfixes**
- notifications-service no longer crashes on startup due to missing migration files
- Clicking the archive icon on a share link page now correctly opens that archive
- Unlisted shares of records now correctly show the record's thumbnail
- Unlisted share pages for records now correctly show the "My Archive" icon and button if the viewer is logged in
- Web app now correctly displays negative storage amounts in transaction history

## January 8, 2026
**Process**
- Change the dev app URL for compatibility with WPEngine
- Turn off dependabot for donations-firebase (because we intend to move this functionality to stela soon)
- web app correctly uploads its sourcemaps to Sentry again (internal bug fix)
- Archivematica deploys now work more smoothly when recovering from broken states
- Cloudwatch now monitors our Archivematica instances to make sure their pods are running
- Dependency updates in back-end, web-app, upload-service, notification-service, sftp-service, stela
- Added some unit tests for sftp-service
- Streamlined CI workflows in sftp-service
- Enabled codecov in sftp-service
- Increased the disk space available to the Archivematica EKS cluster's nodes in hopes of preventing kubelet crashes
- Update Kubernetes for stela and Archivematica
- Update stela deploy process to make adding new services easier
- Update Archivematica to 1.18 (and Archivematica's storage service to 0.24)

**Bugfixes**
- web app now falls back to standard user authentication when viewing share links with greater restriction levels than "unlisted"
- Tags now appear correctly in the sidebar when viewing a shared item
- When inviting a member to an archive, clicking the role assigned to the new member now correctly opens a dropdown to edit the role

**New Features**
- .wacz files are now recognized as web archive files by the Permanent application
- Add internal admin endpoint now exists to make storage corrections to user accounts

# 2025

## December 11, 2025
**Bugfixes**
- Fix editing metadata on shared records

**Process**
- Dependency updates: upload-service, stela, sftp-service, notification-service
- Run dependabot less frequently
- Move dev app server location (for WPEngine move)

**New features**
- Add "description" to PATCH for records (for bulk edit via CSV)

## December 4, 2025
**Process**
- Dependabot cadence adjustments in web-app
- Dependency updates in web-app, sftp-service, stela, notification-service, upload-service, donations-firebase

**New Features**
- We now add metadata extracted by Archivematica to video records

**Bugfixes**
- sftp-service builds again after reverting an incompatible update to the uuid package
- Sticky footer no longer disappears upon interaction with the share page
- Public link to records work again

## November 25, 2025
**Bugfixes**
- Only refund storage with a ledger entry
- Optimize Archivematica dashboard queries
- Fix flaky prod DNS with EKS add-ons

**Process**
- Fix flaky test in web-app
- Dependency updates for web-app, donations-firebase, notification-service, sftp-service, stela, upload-service

## November 18, 2025
**New Features**
- New share page now supports exploring nested folders (this remains behind a feature flag)
- The record table now has a column to store time data with varying precision (using the Library of Congress EDTF). This data is not yet surfaced in any UI
- Embedded metadata extracted from image files by Archivematica is now used to populate record metadata fields

**Process**
- Dependency updates to web-app, stela, sftp, donations-firebase, back-end, notification-service, upload-service
- functional tests now use the most up-to-date API calls for creating records

**Bugfixes**
- Breadcrumbs now work correctly in the share workspace when the user is also a member of the archive where the shared folder lives

## November 13, 2025
**Process**
- Enable auto-merge for dependabot PRs on notification-service, stela, upload-service, web-app
- Dependency updates for web-app, notification-service, upload-service, stela
- New web-app linting rules
- Change database container name in stela tests
- Add dependabot for back-end

**Bug fixes**
- Fix CI name for back-end
- Increase PHP memory limit for opening large folders

**New features**
- Run Archivematica on copied files (not just new uploads)
- Create/edit/delete share links (hidden behind a feature flag on higher environments)

## October 28, 2025
**Process**
- Dependency updates in web-app, upload-service, sftp, stela, notification-service

**Bugfixes**
- Move and copy modals in the web-app appear as expected again

## October 21, 2025
**Process**
- Dependency updates to web-app, upload-service, donations-firebase, stela, notification-service, sftp-service
- Increase some volume sizes for the dev Archivematica instance

**Bugfixes**
- GET /record now returns the records in the order requested, fixing a bug in web-app that mismatched thumbnails to files. This ordering behavior should not be relied upon in the future
- Copied files are no longer assigned the 256-wide thumbnails of the file they were copied from

**New Features**
- Added a GET /archives endpoint supporting search by archive names; for admin users this surfaces owner contact information for public archives

## October 16, 2025
**Process:**
- Update AMIs for Archivematica Kubernetes
- Web-app linting rules
- Dependency updates for stela, upload-service, notification-service, sftp-service,
- Update to Node 24 everywhere (Except on lambdas)

**Bug fixes:**
- Fix the modal for choosing an archive to accept a share
- Fix "skip" buttons on onboarding
- Fix stale thumbnails in right side "details" view

**Features:**
- Show preview for unlisted shares (not yet being created in the UI)
- Show unlisted shares view for users without an account

## October 9, 2025
**Process**
- Dependency updates to web-app, sftp-service, notification-service, upload-service, stela
- Use new stela endpoint for folder access in web-app
- Remove dotenv from notification-service
- Update AMIs used for stela's EKS nodes
- access.folder_linkid is now a foreign key

**Bugfixes**
- Thumbnails for public folders are once again displayed correctly
- Updating a phone number now makes the new phone number unverified, regardless of the previous phone number's verification status

## September 25, 2025
**Process**
- Dependency updates in sftp-service, upload-service, notification-service, stela, web-app
- Remove unnecessary dependencies from web-app

## September 18, 2025
**Process**
- Donations-firebase upgrade to Node 22
- Dependency updates for stela, web-app, upload-service, notifications-service, sftp-service
- Update openseadragon (this means image viewing will no longer work in IE 11)
- Update Archivematica and stela deployment pipelines

## September 11, 2025
**Process**
- Dependency upgrades in web-app, sftp-service, notification-service, sftp-service, upload-service, and stela

## September 4, 2025
**Process**
- Remove unneeded web-app and stela dependencies
- Update sftp-service, stela, upload-service, web-app dependencies
- Ignore specific revisions for git blame on web-app
- Remove deprecated build flag for web-app
- Add missing back-end constant
- Documentation updates

**Bugfixes**
- Remove persistent spinner on account settings modal

## September 1, 2025
**Fixes**
- Donation processing properly resolves

## August 29, 2025
**Process**
- Dependency updates to stela, notification-service, sftp-service, upload-service, and web-app

**Changes**
- Modification of account settings section labels on web-app

## August 21, 2025
**Process**
- Dependency updates to stela, notification-service, sftp-service, upload-service
- Dependency updates to web-app (including upgrade to Angular 20)

**Bugfixes**
- cloudPath is now set correctly in the database for copied files

## August 18 2025
**Process**
- Dependency upgrades
- Rotated mailchimp keys

**Fixes**
- Timeline navigation interface bugfixes
- Large file upload bugfixes

## August 6, 2025
**Process**
- Add debug certificate for Android deeplinks
- Fix image builds
- Reduce size of taskrunner volumes
- Upgrade to Angular 19 and move to eslint 9
- Reduce number of taskrunners

## July 29, 2025

**Process**
- Update the web app to Angular 18
- /share/requestShareAccess now supports V2 requests
- dependency updates to notification-service, upload-service, donations-firebase, and stela

**Bugfixes**
- web app no longer displays an error on successful uploads of large files
- web app now disables phone number verification when an account has no phone number
- Uploads to shared folders are working again

## July 24, 2025

**Process**
- Dependency updates for stela, sftp-service, notification-service, upload-service
- Supply FontAwesome token correctly in web-app
- Archivematica: Add index on Jobs table
- Improve stela linting
- Fix stela build
- Log thumbnail errors in stela
- Update Storybook
- Archivematica: Remove unnecessary rclone call
- Update to Angular 18

**Bugfixes**
- Stop erroring on large uploads
- Fix upload-to-shared-folder bug
- Disable "verify phone number" when no phone number is given
- Mark "publish" action complete on checklist when someone uploads directly to their public workspace

## July 10, 2025
**Process**
- Dependency updates in stela, upload-service, sftp-service, notification-service, web-app
Code analysis and quality control updates to stela, upload-service, sftp-service, notification-service, web-app
- stela now uses native fetch

**Bugfixes**
- Uploads can be 0-byte sized even if they are created as multipart uploads.

**New Features**
None

## July 2, 2025
**Process**
- Dependency updates in stela, upload-service, sftp-service
- Deactivate the broken cron for hard deleting records
- Stop unnecessarily pinning the npm version in stela build containers
- Add Prettier formatting to upload-service

**Bugfixes**
- Hyperlinks in description fields are clickable again
- Uploading to the public workspace now correctly marks the archive as having public content

**New Features**
- Archivematica processing is now triggered asynchronously through stela
- Uploading 0-byte files is now allowed

## June 26, 2025
**Process**
- CI fix for missing packages in stela.
- Dependency updates in stela.

**Bugfixes**
- General fix when validating properties in back-end; they can now contain a value of 0.
- Fix to v2 upload api endpoint permission checks.

## June 17, 2025
**Process**
- Dependency updates in upload-service, web-app, sftp-service, and stela
- stela's record and folder endpoints no longer include the shareLink field in their responses, because it was neither used nor useful.

**Bugfixes**
- /registerRecord no longers triggers Archivematica processing synchronously, so Archivematica outages will no longer affect the PHP API's performance

**New Features**
- share links returned by the stela API now have a creatorAccount field
- GET /share-link can now be called without being logged in (because some shares can be viewed without being logged in)

## June 13, 2025
**Process**
- Add timeouts and more threads to PHP-fpm configuration, to make deadlocks less likely
- Turn on more PHP-fpm logging so we can determine why deadlocks happen if they do
- Add a health check endpoint to the PHP API
- Return to using 2 task runners in staging

**Bugfixes**
- Correctly handle payer accounts when checking whether sufficient storage is available for a multi-part upload.

## June 10, 2025
**Process**
- Dependency updates to upload-service, notification-service

**Bugfixes**
- stela should no longer be rate-limited by fusionauth during SFTP uploads

## June 5, 2025
**Bugfixes**
- Correctly propagate 429 errors from FusionAuth in the stela API

## June 3, 2025
**Process**
- Update the github actions runner for donations-firebase
- Dependency updates to donations-firebase, sftp-service, notification-service, upload-service

**Bugfixes**
- stela now returns 429 if it runs into a rate limit from FusionAuth

**New Features**
- Captcha styling now matches glam login page
- SFTP now retries on receiving a rate limit error, and retries over a longer period of time

## May 22, 2025
**Process**
- Add extra taskrunners to clear queue backlog

## May 20, 2025
**Process**
- Dependency updates to sftp-service, notification-service, upload-service, donations-firebase

**New Features**
- Added a cron to keep file URLs from expiring (so GET endpoints don't always have to check and update expired ones)

## May 16, 2025
**Bugfixes**
- Revert adoption of v2 GET /records endpoint and of v2 requests to /folder/getWithChildren in the web app
- SFTP now correctly returns not found errors when API calls to stela fail to find the requested resource

## May 15, 2025
**Bugfixes**
- SFTP now throws the correct error in certain cases where the archive it's trying to access doesn't exist
- SFTP now correctly uses PermissionDeniedErrors in some cases where it formerly used InvalidOperationForPath errors
- SFTP now handles requests to close directory handles correctly
- SFTP now returns NO_SUCH_FILE rather than a generic FAILURE when asked to open a directory or file that doesn't exist
- SFTP now returns NO_SUCH_FILE and PERMISSION_DENIED errors as appropriate from MKDIR operations, rather than always returning a generic FAILURE
- Tags now display correctly and can be updated in the web app again
- PDFs and images display correctly again in the web app
- SFTP now consistently returns PERMISSION_DENIED codes when it gets corresponding errors from the Permanent API
- Failing email verification no longer navigates the user to phone number verification in the web app
- File controls now display greyed-out in the web app when no relevant item is selected, rather than being hidden altogether
- Location metadata displays correctly in the web app again
- SFTP now returns OP_UNSUPPORTED for unsupported operations rather than a generic FAILURE

**Process**
- Use more specific and consistent variable names related to the Permanent filesystem in SFTP
- Rename SFTP's OperationNotAllowedError to PermissionDeniedError
- Checks for path validity in SFTP are now more robust
- Dependency updates to sftp-service, notification-service, upload-service

## May 7, 2025
**Process**
- Remove some unneeded files from stela
- Update nodesource installation for EC2 instances
- Dependency updates in infrastructure, stela, upload-service, notification-service
- web-app now uses stela to get records and folder contents

**New Features**
- stela's GET /records endpoint now includes record locations in its responses
- stela's GET /records and GET /folders endpoints now include more detail about the archives the records and folders are in
- stela's GET /records and GET /folders endpoints now include information about the share link used to access those items, if they are accessed via share link

**Bugfixes**
- Location updates on records now work correctly
- account space lambda now ignores uploads to nonprofit archives
- Web app no longer includes an irrelevant "Original Format" field for folders
- Remove a redundant, improperly handled error type from sftp-service
- Long folder names now wrap in the breadcrumbs on the public view of archives

## April 29, 2025
**Process**
- Dependency updates in stela, sftp-service, upload-service, infrastructure
- Stop installing unnecessary global packages on our EC2 instances
- Stop sending unnecessary PII into Mixpanel

## April 24, 2025
**Process**
- Add a FontAwesome key argument to web-app's docker file
- Remove redundant node/types dependency in stela
- Dependency updates in stela
- Deadline text removed from signup/signin page
- Add a .editorconfig file to stela
- Add more dependabot coverage to stela

**New Features**
- web-app can create unlisted share links (this is still behind a feature flag)
- calls to /inviteSend will now generate analytics events

## April 17, 2025
**Process**
- Dependency updates to sftp-service, upload-service
- Drop unused database tables
- Update upload-service to Node 22
- Add Node 22 to our deployed infrastructure
- Make account.defaultarchiveid, folder.archivenbr, folder.locnid and email.accountid foreign keys in the database
- Update stela tests to account for folder.locnid being a foreign key
- Drop a redundant DB index on folder.archivenbr
- Refactor stela docs, and commit the docs HTML so it can be served via Github Pages

**New Features**
- Added invite codes for Marmia and the National End-of-Life Doula Alliance

## April 8, 2025
**Process**
- Clean up dependabot rules in upload-service
- Use archivematica-generated thumbnails in social previews when available
- Add admin endpoint to backfill the storage ledger for former nonprofit archives
- Updated EKS clusters
- Dependency updates in stela and upload-service

**Bugfixes**
- Account space update lambda will no longer fail when records have multiple files

## April 3, 2025
**Process**
- Optimize v2 GET folder and record queries
- Add API designs for notification endpoints
- Update the account space lambda to use file.size over record.size
- Call V2 version of invite/share
- Add support for passing arrays to Stela GET requests in web-app
- Update FamilySearch authentication URL in testing environments
- Update dependencies in sftp-service

**Bugfixes**
- Only return `NO_SUCH_FILE` if a resource truly wasn't found in SFTP
- Retry on various 5xx errors in SFTP

## March 31, 2025
**Bugfixes**
- Send dates to `record/update` endpoint correctly.

## March 27, 2025
**Process**
- Call V2 endpoints when inviting new users by email and updating records
- Add invite codes for upcoming conferences
- Remove unused code in back-end
- Dependency updates in upload-service, sftp-service

**Bugfixes**
- Searching tags and custom metadata works again

## March 20, 2025
**Process**
- Call V2 endpoint when redeeming promo code
- Dependency upgrades in stela, upload-service

## March 13, 2025
**New Features**
- Add GET /folder/{id}/share-links endpoint
- Add GET /archive/{id}/folders/shared endpoint
- Add createdAt and updatedAt fields to file objects returned by the stela (v2) API
- Add failOnDuplicateName flags to folder/post and record/registerRecord endpoints
- Add support for SFTP authentication to stela
- In SFTP, distinguish between folders and records in a more efficient way
- stela's queries to get folders and records are much faster now
- sftp-service makes far fewer API calls, and thus is much faster now

**Bugfixes**
- Wrap text on description fields in the web app
- Stop sending events when no one is logged in in the web-app
- When GET folder/{id}/children is called, omit children they're not allowed to see, rather than erroring if such children exist
- Ensure SFTP will fail if it erroneously tries to create a duplicate folder or record

**Process**
- Update sftp-service to Node 22
- Dependency updates in web-app
- Add stela domain to SFTP env vars

## March 11, 2025
**Process**
- Swap out Legacy Lab promo on sign in
- Update sftp-service to Node 22
- Dependency updates in stela, sftp-service, upload-service

**New Featuers**
- Add GET record/{id}/share-links endpoint
- Add DELETE /share-links endpoint

## March 4, 2025
**Process**
- Fire events on public gallery views
- Dependency updates in upload-service, sftp-service
- Update Github Actions runners in stela and back-end
- Fire events when invitations are created with V2 requests

**New Features**
- Added V2 request support to /invite/byEmailAddress, /invite/inviteSend, and /invite/Share
- Added GET /folders/{id}/children endpoint to return a folder's children

**Bugfixes**
- GET /folders will now return folders without a folder_size record in the database
- V2 requests to /record/update now correctly update the record

## February 25, 2025
**Process**
- Dependency upgrades in upload-service, sftp-service, web-app
- We now fire events when a record is updated
- We now fire events if someone enters an incorrect storage code

**Bugfixes**
- Legacy lab promo link is now clickable
- Files with numerical disambiguators appended to their names now use those same disambiguators in Permanent, if available
- You can now press Enter to submit an MFA code, rather than clicking
- Fix a security vulnerability related to invitations

**New Features**
- The storage dialog now has a link to the redeem storage tab on its main tab
- Copy changes to the Redeem Storage Code tab
- Reorder tabs in Archive Settings
- stela now offers a GET /folders endpoint, which supports unlisted share access

## February 11, 2025
**Process**
- Dependency updates to sftp-service and upload-service
- Add initial framework for V3 components to web-app
- Legacy lab promotional image added to the sign in page

**Bugfixes**
- Codes are now properly verified when removing 2FA methods
- Download names of records with numbers appended for disambiguation now try to use the same number present in the display name to better match the source filesystem

## February 6, 2025
**Process**
- Add view_public_gallery to event_action enum in database

**Bugfixes**
- Fix a security vulnerability

## February 5, 2025
**Process**
- Dependency upgrades in sftp-service, stela, upload-service
- Add SITE_URL env variable to stela

**New Features**
- Add POST share-links endpoint to stela
- Support access to records via unlisted share token
- Add links to New User Checklist

**Bugfixes**
- Stop expecting archiveNbrs to be made of digits in collision detection
- Fix search bar clearing when selecting a share access role
- Fix edge case bugs for Public Link generation
- Fix tags on public search
- Fix public search links
- Fix missing back button in public archives

## January 28, 2025
**Process**
- Set up announcement banner for possible downtime due to FusionAuth database upgrades
- Dependency upgrades in web-app, stela, sftp-service
- Added more error logging in back-end

**Bugfixes**
- Updated login page now supports announcement banner

## January 23, 2025
**Process**
- Add database field to mark share URLs as unrestricted
- Improve stela test coverage
- Fix misleading Date types in stela
- Format web-app code with Prettier
- Dependency updates in back-end, sftp-service, upload-service

**Bugfixes**
- Fix public search thumbnail size
- Fix extra archive accept in Glam onboarding
## January 15, 2025
**Process**
- Delete unused code in back-end
- Correct typo in event.action enum in the database
- Dependency updates in sftp-service, upload-service
- Break up test fixtures in stela, so they're decoupled across the controllers

**New Features**
- Added PATCH /folder endpoint in stela, which is capable of clearing date fields
- Added explainer text to the archive search in the share modal
- The strength of a user's password is now evaluated and displayed during sign up
- (internal) Storybook designs can now be accessed at <env>.permanent.org/storybook

**Bugfixes**
- Fixed permissions bug in stela's PATCH /record endpoint
- Fix a bug that prevented turning off MFA using phone numbers that include country codes
- Fix a bug that broke search in public archives
- Fix a race condition in PA number generation that caused some uploads to fail during large batch (e.g. SFTP) uploads
- Add a temporary cleanup tool to fix corrupted data from the copied folder deletion bug we fixed last week.

## January 8, 2025
**Process**
- Delete unused code from back-end: share functions, folder link task, archive number code, folder deletion flow
- Refactor web-app's Github Actions workflows
- Dependency updates in upload-service, sftp-service

**Bugfixes**
- Fix location picker background
- Fix issues with folder deletion
# 2024
## December 19, 2024
**Process**
- Update onboarding Storybook demo to account for feature flag an session changes
- Include client in Stripe transaction descriptions
- Dependency updates in upload-service, sftp-service

## December 12, 2024
**Process**
- Dependency updates in upload-service, notification-service, web-app, sftp-service
- web-app's storybook previews are now available online
- Designs for new share endpoints added to stela

**Bugfixes**
- New onboarding flow now picks up where the user left off if they navigate away mid-onboarding
- Older dialogs deactivated in the new onboarding flow

**New Features**
- Search by tags in public archives
- A loading spinner now displays while we process storage purchases
- New icons in the new onboarding flow
- New onboarding flow can now be activated by feature flag

## December 5, 2024
**Process**
- Call v2 version of registerRecord in web-app
- Fire SNS events from event endpoint
- Fire events on creating a record
- Adjustments to new (not yet visible) onboarding experience
- Dependency upgrades for sftp-service, upload-service, and stela

**Bugfixes**
- Fix FamilySearch Import Modal

**New Features**
- Locations can now be set to null in Stela's record update endpoint

## November 21, 2024
**Process**
- Dependency updates in back-end, upload-service, sftp-service, donations-firebase
- Endpoints that create shares have been updated to avoid N+1 database call scenarios

**Bugfixes**
- Dragging a folder into the public workspace to initiate a download works again
- A session bug that threatened to break CSRF checking on certain API calls has been fixed
- Downloading multiple files with the same name at the same time now works

**New Features**
- System emails are now sent from [no-reply@permanent.org](mailto:no-reply@permanent.org)
- Design updates to the last screen in the onboarding flow
- web-app now preferentially displays Archivematica-generated access copies, if they exist for a given record

## November 12, 2024
**Process**
- Fix and adjust sqlfluff version in back-end
- Dependency upgrades in upload-service, sftp-service, and back-end
- Glam onboarding style adjustments (not user visible)
- Feature flag fixes for retool app support

**New Features**
- Email opt-in on signup page
- Delete feature flag admin endpoint

**Bugfixes**
- Fix bug where you can't open some public record links
- Remove unnecessary session locks
- Fix video processing in local environment

## October 29, 2024
**Process**
- Framework added to the web app to retrieve feature flag information
- Dependency upgrades in upload-service and sftp-service

**New Features**
- An endpoint for admins to create feature flags now exists (internal feature)
- An endpoint to retrieve feature flags now exists
- Glam onboarding from share pages now include folder or file icons depending on what has been shared

**Bugfixes**
- The location picker can once again be closed

## October 23, 2024
**Process**
- Dependency updates in donations-firebase, notification-service, permanent-sdk, sftp-service, and upload-service
- Replace vagrant with docker for local development environments
- Design adjustments for new onboarding screens (not yet visible)

**New Features**
- New design for sign in/sign up page on the web-app

**Bugfixes**
- Fix country drop down field in billing address form

## October 17, 2024
**Process**
- Functional tests now create archives in a separate API call from account creation, rather than using the deprecated option to create account and archive at the same time
- Github actions code in stela is now less repetitive
donations-firebase now takes its Stripe keys from Github secrets upon deployment
- Dependency updates in upload-service, sftp-service, and web-app
- Improved test coverage in stela
- Routine rotation of Stripe keys

**New Features**
- The term "tags" has been replaced with the term "keywords" in the web app
- The profile "About" section now preserves linebreaks

**Bugfixes**
- The "create my archive for me" option in onboarding no longer creates two archives
- Attempting MFA with an expired token now yields an error that says the token is expired, rather than incorrect


## October 10, 2024
**Process**
- Dependency upgrades in upload-service, sftp-service, web-app
- Add status check failure alerts to EC2 instances
- Add additional mixpanel events

**Bugfixes**
- Fix "view on web" button in archive profile dialog
- Fix archive profile photo / banner picker appearing below archive profile dialog

## October 3, 2024
**Process**
- Add Archivematica cleanup tests to CI checks in stela
- Dependency upgrades in stela, notification-service, donations-firebase, sftp-service
- Add API specification for global feature flag create, update, and read endpoints
- Analytics events originating from the /event endpoint now always include emails

**Bugfixes**
- The web app no longer double counts storage increases for display purposes upon promo code redemption
- Tags and other archive data now load correctly on non-MFA logins

**New Features**
- Descriptions now preserve whitespace as entered
- Thumbnail CDN URLs will now be refreshed via cron ~1 month before they would expire.

## September 19, 2024
**Process**
- Dependency upgrades in sftp-service, notification service
- Improvements to new onboarding screens (not yet visible)

**Bugfixes**
- Fix issues with terraform config in stela

## September 13, 2024
**Process**
- Dependency upgrades in web-app
- Improvements to new onboarding screens (not yet visible)

**Bugfixes**
- Remove duplicated GLAM components in current onboarding flow

## September 10, 2024
**Process**
- Dependency upgrades in upload-service, donations-firebase, sftp-service, and web-app
- Design documentation of the future state of our authentication API has been added to stela

## September 5, 2024
**Process**
- Dependency updates in sftp-service
- Improvements to new onboarding screens (not yet visible)
- Update source of Postgres and increase apache logging

**Bugfixes**
- Fix appearance of timeline view
- Log out user when their authentication token expires when calling a V1 endpoint

**New Features**
- Display success/error message in gift code redemption modal

## August 29, 2024
**Process**
- Dependency updates in sftp-service, upload-service, webapp
- Make web-app compatible with a docker-based local environment
- Added lambda handler for attaching Archivematica thumbnails to Permanent records (not yet active)

**New Features**
- Design changes to new onboarding screens (not yet visible)
- Design changes to new Welcome to Permanent screen (not yet visible)

**Bugfixes**
- Fix reset password deeplinking on iOS tablets

## August 22, 2024
**Process**
- Dependency updates in notification-service and sftp-service

## August 6, 2024
**New Features**
- Update navigation bar for redesigned onboarding flow (currently hidden)

**Bugfixes**
- Fix stela's request validation (this fixes a bug that was never deployed to production)

**Process**
- Dependency updates in upload-service and sftp-service
- Use Angular's dialog module in web-app, replacing our outdated custom dialog module
- Add a Mixpanel event for Tightknit sign-ins
- Add thumbnail256 and thumbnail256CloudPath to RecordVO and FolderVO
- Log an event (to the database and Mixpanel) on account updates
- Use v2 requests to account/update in web-app


## August 1, 2024
**New Features**
- New admin endpoint for fetching promo codes
- Allow removing self from an archive
- Enable new user checklist for new accounts
- Add event for account updates

**Process**
- Dependency upgrades in sftp-service, web-app
- Enable new linting rule in web-app
- Add thumbnail256 field to record and folders
- Add feature_flag table

## July 25, 2024
**New features**
- User 2FA self management
- Backend endpoint to allow leaving an archive (this will need front end changes to be useable)

**Bugfixes**
- Fix event calls

**Process**
- Improved documentation for setting up stela
- Code to update account space asynchronously
- Dependency updates for stela, upload-service, and sftp-service

## July 19, 2024
**Bugfixes**
- Fix some links being broken due to checklist code

## July 18, 2024
**Process**
- Add additional hidden code for redesigned onboarding
- Dependency upgrade in web app

**Bugfixes**
- Remove CSS imports from web-app stylesheets

## July 16, 2024
**Process**
- Formatting improvements in back-end
- Standardize fixture naming in stela
- Turn off computationally expensive unused Zoho integration job
- Turn on performance tracking feature in database
- Update Kubernetes version on EKS clusters
- Dependency upgrades in sftp-service, upload-service, back-end

**New Features**
- Checklist only appears on default archives (checklist is still hidden in general)
- Add day-of-week labels to the date picker
- Use a Sunday to Saturday calendar for the date picker
- Use SSL database connections for increased security
- Integrate 2FA management API into the web-app (feature still hidden)
- Redesigned create archive page (hidden)
- Improve performance of endpoints heavily used in SFTP uploads by not unnecessarily locking the session

**Bugfixes**
- stela's IP extraction middleware now handles headers with a list of IPs

## June 25, 2024
**Process**
- Dependency updates for donations-firebase, notification-service, sftp-service, stela, upload-service, and web-app
- Format back-end code with prettier
- Upgrade and configure codecov integration in web-app

**New Features**
- New 2FA management endpoints in stela
- Add and adjust components for use in the new member checklist (not activated in production yet)

## June 12, 2024
**Process**
- Deploy Archivematica cleanup cron
- Dependency updates for web-app, upload-service, and sftp-service

**New features**
- Implemented the API for the new member checklist
## June 4, 2024
**Process**
- Updated Debian instances to Debian 12
- Dependency updates in upload-service and sftp-service

**Bugfixes**
- Stop erroneously sending donation receipts upon storage purchases

## May 30, 2024
**Process**
- Update dependencies for sftp-service and upload-service.
- Delete unused MySQL migration scripts
- Various back-end code formatting changes with Prettier
- Enable new linting rules in web-app
- Call certain V1 endpoints with Authorization header in web-app

**New Features**
- Add description field to searched items
- Add account property to hide checklist
- New endpoint for getting two-factor auth information
- New web-app component for selecting archive typ
- Include device data on mixpanel events
- Record analytics events on some back-end endpoint calls


## May 9, 2024
**Process**
- Fix web-app CI
- Update dependencies for web-app, sftp-service, back-end, donations-firebase, and upload-service
- Store files in /originals folder on S3

**New features**
- Folder caching on web app

## April 30, 2024
**Bugfixes**
- Prevent left hand panel and file workspace from getting out of sync regarding which archive a user is in
- Handle text wrapping better in item descriptions
- Fix upload button for older browsers

**Process**
- Refactored RecordVO and added tests in web-app
- Dependency updates in upload-service and sftp-service

## April 25, 2024
**Bugfixes**
- Fix bug causing left side archive info to not match the file list items displayed

**Process**
- Remove Facebook integration messaging from web-app
- Refactor web-app MessageService

**New features**
- Add new checklist endpoint

## April 17, 2024
**Bugfixes**
- Let users log in even if they are removed from their default archive
- Store emails in lowercase
- Fix copy so that we don't have orphaned records with no parent folder

**Process**
- Add account space to /login response
- donations-firebase, notification-service, sftp-service, upload-service dependency updates
- Update Stripe API and client
- URL-encode filenames in tests

**New features**
- Add admin endpoint to recalculate record thumbnails

## April 10, 2024
**Process**
- Formatting improvements in back-end
- Github actions update in web-app
- New linting rule in web-app
- Dependency updates in upload-service
- Rotate FusionAuth API key
- Documentation updates in stela

**Bugfixes**
- Attempting to send a text message to a missing phone number now results in the correct error
- You can now upload a file multiple times in a row without refreshing

## April 3, 2024
**Process**
- Update donations-firebase, web-app, upload-service, notifications-service dependencies
- Prettier formatting for PHP
- Fix inconsistent web-app unit tests

## March 28, 2024
**Process**
- Update donations-firebase, web-app, upload-service, sftp-service, notifications-service, stela dependencies
- New linting rules for PHP
- Prettier formatting for PHP
- Explicitly add a folder link to shares
- Fix more strtolower deprecation warnings

**New features**
- Give users a specific error if an upload fails because of permissions
- Add glam checkbox
- Send Mixpanel calls to the back-end API from the web-app

## March 12, 2024
**Process**
- Dependency updates in sftp-service, upload-service, and web-app
- New linting rules in back-end
- Update node version in upload-service's Dockerfile (used for testing)
- web-app now passes archive type "group" instead of "family" in API calls

**Bugfixes**
- Stop passing nulls to PHP functions for which this is deprecated
- Pass a valid comparison function to PHP's usort function

**New Features**
- Added POST /api/v2/event endpoint for recording events in our database (and optionally Mixpanel)
- Added POST /api/v2/promo endpoint, allowing admins to create promo codes

## March 6, 2024
**Process**
- Update dependencies for donations-firebase, sftp-service, and upload-service.
- Enforce more PHP linting rules
- Enforce more web-app linting rules

**Bugfixes**
- Fix rare web-app test failure
- Fix permission errors when searching in subfolders

## February 28, 2024
**Process**
- New button component and form input component for GLAM
- New key source for PHP packages
- Enforce more PHP linting rules
- Update dependencies for upload-service, donations-firebase, and stela
- Add a new event table
- Accept the "group" type for archives
- Remove deprecated PHP constant
- Speed up stela local tests
- Update back-end Twilio client

**Bugfixes**
- Fix copying folders
- Fix public search

**New features**
- Display text files in the browser

## February 21, 2024
**Process**
- New linting rule in back-end
- CI fix in back-end
- Dependency updates in web-app

**New Features**
- Banner to direct users to the mobile app on mobile web
- Add RootsTech 2024 promo codes
- New toggle component in web-app (added, not yet used)

## February 14, 2024
**Process**
- PHP linting rules
- Handle a file not found error so the client gets a sensible response

**New Features**
- Tell the user the destination of their uploaded file(s)
- Indicate which fields are editable in the record editor

## February 8, 2024
**Bugfixes**
* Fixed issue with picking a new banner/profile image.

## February 7, 2024

**Process**
* Add and enforce new back-end linting rules
* Web-app, sftp-service, and upload-service dependency updates
* Upgrade to Angular 17

**Bugfixes**
* Fix how profile completion percentage is calculated
* Handle error if ProcessUploadedRecord can't find the file
* Throw invalid request error if tags is empty string in v2 search
* Fix permission check when updating profile items
* Return full SharebyUrlVO on successful share link update

**New Features**
* Fetch featured archives from API
* Accept v2 requests to /share/updateShareLink

## January 30, 2024
**Process**
- Dependency updates in upload-service and sftp-service
- Added /admin/account/set_null_subjects endpoint to clean up accounts missing subjects due to age or the bug we fixed last week
- Update the transaction email client library in back-end

**Bugfixes**
- Fixed authentication bug in /share/updateShareLink
- The assetlinks.json file used for Android deeplinking will now be properly set on the backend instance

**New Features**
- Added "Your Public Archives" section to public gallery
- /share/generateShareLink now supports v2 requests

## January 25, 2024
**Process**
- New deeplinking updates for iOS

**Bugfixes**
- FusionAuth account IDs are now recorded in all account creation flows

**New Features**
- /share/generateShareLink now supports v2 requests
- Profile information of public archives can now expand/collapse on mobile web

## January 23, 2024
**Process**
- New deeplinking updates for Android and iOS
- Deprecation fixes: fix casting to int, remove utf8_decode and utf8_encode, check for null argument to is_file, update Stripe client, stop passing null to DateTime constructor
- Error (instead of warn) on new web-app linting rule

## January 22, 2024
**Bugfixes**
- Share link creation permissions check

**Process**
- Upgrade PHP libphonenumber and call Guzzle correctly
- Stop setting dynamic properties in VO constructors

**New features**
- Login is case-insensitive

## January 19, 2024
**Bugfixes**
- Fix some PHP deprecation warnings
- Reduce Sentry sampling rate
- Fix large file uploads

## January 17, 2024
**Bugfixes**
- Fix error in Firebase JWT validation
- Fix issue with permissions in share link generation

**Process**
- Upgrade back-end, upload-service, and sftp-service dependencies
- Update Mixpanel events in web-app
- Upgrade to PHP 8.3
- Upgrade to Debian 11

## January 10, 2024
**Bugfixes**
- Confirmation message for upload to a public folder now appears when file is submitted via drag-and-drop
- Display an error message when upload is attempted with a zero-byte file
- Viewers can now get links to public archive items
- Public gallery page no longer redirects users with invalid sessions to the login page
- Attempting to create an archive without a session now causes the correct error

**Process**
- Enable linting rules in web-app
- Improve formatting in back-end
- Dependency updates in sftp-service, upload-service, and back-end
- Remove unused Facebook integration code from back-end
- Update back-end to PHP 7.4
- Standardize how apt source files are copied to images
- Install packer plugins explicitly during image builds

# 2023

## December 12, 2023
**Bugfixes**
- Return custom metadata correctly for folders
- Make it easier to highlight text in modals
- Make archive.public a boolean everywhere
- Fix archive search
- Return size for shared folders correctly
- Fix archive rollback / hard deletion
- Update permission checks for profile items and relationships

**Process**
- Improve event tracking
- Update public archive design
- Improve rclone usage documentation
- Stop using ts-node in stela
- Pin the permanent sdk in the sftp-service
- Update sftp-service and upload-service dependencies

**New features**
- Add a setting to allow/disallow deletion over SFTP

## December 5, 2023
**Process**
- Upgrade `web-app` to Angular 16
- Stop waiting to retrieve file data in the `sftp-service`, since it's now returned by `/registerRecord`
- Dependency updates in `donations-firebase`, `sftp-service`, and `upload-service`
- Onboarding emails are now sent from Mailchimp instead of through `back-end`

**Bugfixes**
- Folders with special characters in their names will no longer be duplicated on Permanent when syncing via SFTP/rclone
- Custom metadata is now returned correctly from /folder/get (so will now display correctly for folders)

**New Features**
- Search within an archive now supports searching for internal substrings in file and folder names.
- When searching archives, archives belonging to test accounts will no longer appear in the results.
- Report upload time in the console on the web-app in test environments

## November 29, 2023
**Process**
- Optimize caching in SFTP service
- Include email in Mixpanel requests
- Populate FileVOs in registerRecord response
- Dependency upgrades for sftp-service

**Bugfixes**
- Fix bug with colon in search queries
- Fix issues with panning in file viewer

## November 15, 2023
**Process**
* refactor refresh tokens on SFTP
* upload service dependency updates
* sftp service dependency updates
* remove anonymous checkbox for storage purchases

**Bugfixes**
* expand long titles in public archive

**New features**
* add bulk gifting endpoint
* add email for gift recipients that already have an account
* add UI for multiple gift recipients
* autofill the storage signup promo code from a link

## November 7, 2023
**Process**
- Refactor temporary storage in sftp-service
- Dependency updates in sftp-service, upload-service, and donations-firebase

**Bugfixes**
- A missing value in a FamilySearch fact object no longer causes an error
- A colon in a search query no longer causes an error

## November 1, 2023
**New Features**
- Storage gifting feature interface
- Show gifting amount in invitations
- Add /billing/gift endpoint
- Add notification email send for gift recipients

**Process**
- Give invitees 100 MB
- Enable additional linting rule in web-app

**Bugfixes**
- Upsert to mailchimp on account creation
- Fix parameters in GetToEmailNotificationVOs query

## October 25, 2023
**Process**
* Improved SFTP docs
* Upgrade Storybook and dependencies
* Update SFTP service, notification-service, stela, and upload-service dependencies
* Add human-readable transaction types for gifting

**Bugfixes**
* Show redeemed storage in storage bar immediately
* Tags persist on scroll in folders
* Search works with quotation marks

**Features**
* Backend: transfer storage when an invitation with a gift is first created

## October 18, 2023
**Process**
* Add a new invitation code that doesn't get system-generated emails
* Add a new activity type for non-system-generated emails

## October 17, 2023
**Process**
* Added a test coverage analyzer to web-app
* Dependency updates in upload-service and sftp-service

**Bugfixes**
* Users invited with a storage gift can now sign up even if the inviter doesn't have enough storage to make the gift

## October 11, 2023
**Process**
* Dependency updates in notification-service, upload-service, sftp-service, and web-app
* Fix some unreliable web-app tests
* Check space before gifting storage

**Bugfixes**
* Fix access roles on items returned by shares
* Fix zip file downloads of shared records and folders
* Extend duration of system messages in web-app
* Show "Add Tags" label even if tags already exist

## October 4, 2023
**Process**
* Refresh auth tokens for SFTP service
* Update sftp-service dependencies
* Delete deprecated API endpoints

**Bugfixes**
* Fix email and phone verification
* Storage bar updates after uploading/deleting files
* Use branded icons for image zooming
* Remove extra slash from public archive link

**New features**
* Users can navigate through tags with keyboard arrow buttons
* Add featured archives to database
* Add endpoints to manage featured archives

## September 26, 2023
**Process**
* Dependency updates for sftp-service
* Dependency updates for upload-service

## September 15, 2023
**Process**
* Switch PHP/Apache config to mpm_event + php-fpm
* Add mixpanel events to goal setting flow
* Dependency updates for  upload-service
* Dependency updates for sftp-service

**New Features**
* New onboarding flow focusing on goal setting
* Add alt text metadata field

**Bugfixes**
* Fix "keep me logged in" functionality
* Fix grid/list display buttons
* Fix error when signing into a new account with multifactor authentication enabled

## September 6. 2023
**Process**
* Enable two new linting rules for web-app
* Dependency updates for upload-service
* Dependency updates for sftp-service
* Add SSH key for a contractor
* Change node installation path
* Update SFTP to node 18

**Bugfixes**
* Use correct content type for jpg files, to fix FamilySearch integration
* Search now returns expected results in the workspace

**New features**
* New functional sign up test suite

## August 31, 2023
**Process**
* Dependency upgrades in `sftp-service`
* Set Mailchimp tags in test environments

**Bugfixes**
* Fix scrolling when signing up through a share link

## August 29, 2023
**Process**
* Update featured archives
* Add MixPanel event for signup
* Upgrade upload-service to node 16
* Upgrade notification-service to node 16
* Add linting rules to `web-app`
* Dependency updates in `sftp-service`
* Dependency updates in `upload-service`

## August 23, 2023
**Process**
* Dependency updates in web-app, upload-service, notification-service, and sftp-service.
* Update linting in sftp-service.
* Update featured archives in public gallery.

## August 16, 2023

**Process**
* Activate new linting rules in `web-app`
* Dependency updates in `upload-service`
* Dependency updates in `sftp-service`

**Bugfixes**
* Stop trying to use deleted records as folder thumbnails
* Fix a bug wherein cached login data on the frontend can cause the app to hang if the user isn't actually logged in
* Handle non-sequential writes correctly in SFTP

**New Features**
* Add a service to clean up temporary files created by the SFTP service
* Add alt text field to records (backend only so far)
* Add support for processing smaller, more carefully specified batches with the folder thumbnail regeneration endpoint
* Add messages to SFTP failure statuses
* Display available storage for archives with payer accounts

## August 9, 2023

**Process**
* Dependency updates for sftp-service, permanent-sdk, and upload-service
* Update SDK to Node 18
* Delete deprecated location endpoints from back end
* Change instances of "family" to "group" in web app
* Set up new end-to-end (functional) test
* New linting rules on webapp
* Fix environment typing errors on webapp
* Make dependabot faster and better targeted for permanent-sdk

**Bugfixes**
* Make folder creation requests in small batches

**New features**
* Add an admin endpoint to trigger folder thumbnail generation
* Install/integrate Mixpanel into the webapp

## August 2, 2023
**Process**
* Bump dependencies for notification-service, sftp-service, stela, and upload-service
* Do not run terraform validation for stela when it's not modified
* Enable web-app linting rules: import/no-default-export, import/no-duplicates, import/no-extraneous-dependencies

**Bugfixes**
* Standardize sending empty object instead of empty array from back-end
* Validate giftStorage requests

**New Features**
* Add payer account storage endpoint

## July 27, 2023
**Process**
* More logging of errors for SFTP
* Bump SFTP dependency

**Bugfixes**
* Archive profile modal always opens

## July 25, 2023
**Bugfixes**
* Fix keyword and custom metadata editing in the full screen editor

**New Features**
* Archive owners and managers can now set themselves as the payer account for an archive
* Welcome messages are now more personalized based on how a new user signed up

**Process**
* Delete deprecated invite endpoints
* Dependency updates in `web-app` and `back-end`
* Generate usable folder thumbnails on the back end

## July 19, 2023
**Bugfixes**
* Stop regenerating CDN urls on displayName change
* Make search work with multiple sequential separators

**New features**
* Get all public tags for an archive
* Gift storage endpoint

**Process**
* Set up Sentry for stela
* Add newline-after-import linting rule for web-app
* Delete deprecated device/used endpoint

## July 13, 2023
**Process**
* Unset archives' payer accounts if they become ineligible
* Delete deprecated connector endpoints
* Set up linting on web-app repository
* web-app and sftp-service dependency upgrades

**New Features**
* Use multipart uploads in web app for files over 100MB

## June 30, 2023
**Bugfixes**
* Eliminated a security vulnerability
* Fix arrow buttons for navigating between files
* Fix arrow key navigation while editing metadata
* Fix PDF display on mobile

## June 29, 2023
**Bugfixes**
* Restore search by tag functionality
* Fix display of spreadsheets, presentations, and .txt files

## June 28, 2023
**New Features**
* Add support for multipart upload on the backend
* Add reminder to claim additional storage to the welcome message for users who have storage to claim
* Add "show more" option to view or hide long archive descriptions
* Add payer account property to archives (not yet in use)
* Add option to download original or converted version of files
* Add an endpoint to retrieve the promo code an account signed up with
* Add an endpoint to retrieve all tags on public items in an archive

**Process**
* Use the /data volume for temporary storage in the SFTP service

**Bugfixes**
* Copy corrections in frontend (related to account funding and ownership transfer)
* Flatten multilayer images when converting to .jpgs for in-browser display (previously this conversion failed)
* Fix unclickable links in public archives
* When an archive is transferred to a new owner, the old owner now becomes a manager instead of a curator

## June 14, 2023
**Legacy planning**
* Automate prod deployments for stela
* Allow clearing note to the steward
* Create the legacy contact modal
* Add option to send legacy plan email on ownership transfer, with note
* Let users with MFA see legacy planning
* Show error when trying to update steward to a non-account-holder
* Stop accounts from setting themselves as legacy contact or steward
* Email new legacy contacts and new archive stewards
* Send emails from stela (with MailChimp Transactional API)
* Final legacy planning front-end changes (from QA)

**Process**
* Fix SFTP remote address documentation

## June 8, 2023
**Bugfixes**
* Use proper file extension when downloading converted files
* Fix bug where Archive Profile can't open
* Log out users when their authentication token is expired
* Point web-app to proper API subdomains
* Recolor archive settings modal to be blue

**Process**
* sftp-service dependency updates
* Use updated version of node for upload service
* Add custom redirect

**New Features**
* Add legacy contact modal screens (currently not used in the web-app)
* Add legacy contact API methods to web-app

## May 30, 2023
**Process**
* Dependency upgrades in the SFTP service and web app

**Bugfixes**
* Longer archive descriptions no longer cause the archive title and search bar to overlap with the banner image.

**New Features**
* Add directives modal (hidden until the full legacy planning release)

## May 25, 2023
**Process**
* SFTP service dependency upgrades
* Undeprecate /archive/getByArchiveId endpoint

**Bugfixes**
* Fixed archive title display in public archive
* Made HTML formatting appear correctly on public archives

**Stela updates**
* Fix SSL cert
* Return a steward object with name and email instead of just the account id

## May 17, 2023
**Process**
* Update `sftp-service` dependencies
* Use `country-list` package instead of vendored dataset in web-app

**Bugfixes**
* Fix error preventing TIF files from being viewed

**New Features**
* Public archives are redesigned, including a new search bar

## May 11, 2023
**Process**
* Enable manual runs of the more holistic functional tests
* Configure linting rules in `back-end`
* Update `sftp-service` dependencies
* Apply Prettier formatting in more of `back-end`
* Remove deprecated /account/getAllAccounts endpoint
* Update `upload-service` dependencies

**New Features**
* Connect directive screens (still hidden in production) in web app to the directives API

**Bugfixes**
* Use maximum resolution images when zooming
* Fix search by tag

## May 4, 2023
**Process**
* Upgrade to Angular 15
* Linting: unary_operator_spaces, visibility_required
* Deploy stela to staging
* Update Node to 14 on backend
* Upgrade SFTP service dependencies
* Upgrade upload service dependencies
* Upgrade notification service dependencies

**Bugfixes**
* Show full name of file or folder on hover in public gallery
* Increase MaxRequestWorkers to mitigate against SFTP-caused crashes
* Stop fatal errors when an incorrect share link is opened
* Fix share preview toggle

**New features**
* Backend support for search in public archives
* Add timestamps to legacy contact table (part of directives)

## April 27, 2023
**Process**
- Dependency updates in back end
- Enabled linting rules in back end: `trim_array_spaces`, `trailing_comma_in_multiline`

**New Features**
- Add ability to navigate the metadata editor with the tab key
- Add the feature to zoom in and pan around images

## April 25, 2023
**Process**
- Dependency updates in SFTP service
- stela's POST /directive endpoint takes steward account email instead of ID
- add documentation to SFTP service

**Bugfixes**
- SFTP: fix parameter types for stat handlers
- back-end: Update task runner so timeouts apply to document conversions

## April 19, 2023
**New Features**
- SFTP/SDK: use the new "allow SFTP deletion" setting from backend

**Bugfixes**
- SFTP: throw more specific errors
- SFTP: always resolve calls
- Back-end: retry move operations

**Process**
- Linting: ternary operator spaces
- SFTP dependency updates

## April 13, 2023
**New Features**
- Add SFTP delete
- Add enableSFTPDelete setting to backend

**Bugfixes**
- Handle FamilySearch keys case-insensitively

**Process**
- Add non-security dependabot to SFTP service and update a bunch of dependencies accordingly
- Consistent function naming in SFTP service
- Reorganize CI and deployment to make migrations run in CI

## April 12, 2023
**New Features**
* Archive type can now be updated
* Directive edit screen now exists (but is hidden until the full feature launch)
* SFTP now supports delete operations (but they're presently disabled for all users)

**Process**
* New linting rule on `back-end` standardizes style around increment operations
* `dependabot` is now enabled for `upload-service`

## April 6, 2023
**Process**
* Create v2 account access endpoint
* Linting: enable `space_after_semicolon` rule
* Add new routes for tabs in the Storage Dialog

## March 30, 2023
**Process**
* Rotate token to make slack alerts work
* Linting: single quotes everywhere, single space after construct
* Take DELETE verb on folder/delete

**Bugfixes**
* Long archive names wrap on left side
* Canceling out of the description field now works
* Download works for files with commas in their names
* Update session generation to use random_int
* Make it possible to change archive type

**Bugfixes**

## March 22, 2023
**New Features**
* Directive display screen (built and deployed, but currently hidden in the app itself)

**Process**
* Added `single_line_comment_style` linting rule to `back-end`

**Bugfixes**
* Prevent multiple directives of the same type on one archive
* SFTP now fails explicitly on unimplemented delete
* SFTP stops closing already closed files
* SFTP no longer makes blocking filesystem calls
* SFTP now waits to access files until they're done processing
* SFTP now bypasses the cache when a file is missing

## March 16, 2023
**New Features**
* Add link to Public Gallery page in archive manager

**Process**
* Activate and enforce `short_scalar_cast` PHP linting rule
* Redirect to Fusion Auth in web-app when resetting password
* Add reset password / signup deeplinks

## March 9, 2023
**New Features**
* Add default access role as new share link setting
* Allow admins to transfer archive ownership (for legacy planning)

**Bugfixes**
* Remove uppercase extensions from displayName / user-visible title (to match behavior of lowercase extensions)

**Process**
* SFTP: use archiveNbr instead of archiveId in archive folder naming, show correct dates on folders, be smarter with caching
* Limit to one trigger per directive

## March 1, 2023
**New Features**
* SFTP: cache per user instead of per connection, handle AWS errors, allow null display dates

**Process**
* Notification service dependency update
* Improve downloadName script to handle names ending in "."

## February 23, 2023

**New Features**
* Add support for v2 requests on record deletions
* Update v2 record endpoint to include all files

**Process**
* Remove some SSH keys
* Activate database migrations
* Do account signup in one API call
* Add legacy_contact and directives tables
* Update initial storage gift to 100 MB
* Don't send welcome email to users with specific code
* Remove our fork of vis-timeline in web-app and replace it with the standard release
* Activate and enforce PHP linting rules: `phpdoc_summary`, `phpdoc_single_line_var_spacing`, `phpdoc_to_comment`, `phpdoc_types`.

**Bugfixes**
* Stop treating empty string after dot like a file extension

## February 7, 2023
**New Features**
* Added clarification on supported regions to phone number verification helptext

**Process**
* Added linting rules to enforce more consistency in phpdoc comments
* Updated dependencies in `web-app`, `back-end`, `notification-service`, and `upload-service`

**Bugfixes**
* Updated the Debian Buster AMI used by our EC2 instances, fixing a breakage in our deploy process

## February 2, 2023
**Bugfixes**
* Style fixes on metadata in public gallery: scroll works and tags don't fall off the side of the page
* Change password fix for users with MFA
* Make breadcrumbs clickable in public archive

**Process**
* Linting: no alias tag and no "package" tag
* Describe new migrations correctly in README
* Tag new mailchimp entries with invitation type
* Add giveaway banner in app
* Dependency updates in donations-firebase and web-app

**SFTP Service**
* Update instructions for running rclone against Permanent
* Bugfixes: improved file vs folder detection, skip records that failed processing (i.e. have no original files), handle archive/folder paths with numbers in their names, get files for all records, get size and updated time of files correctly

## January 25, 2023
**Process**
* Add wiggle room for JWT timestamps
* presignedPost v2 now returns the url, not the whole object
* Dependency updates for web-app, upload-service, and notification-service
* Add all new users to Mailchimp (again)
* Ignore deleted files when setting downloadName
* Fix phpdoc indentation
* Set up for Postgres migrations
* Fix config loading
* Paginate downloadName script

## January 18, 2023
**New Features**
* Add new custom metadata manager
* Remove custom metadata values from the tag manager

**Process**
* Remove more unused MySQL code
* Activate and enforce phpdoc_annotation_without_dot linting rule
* Throw useful ApiException for MicroserviceClient::MakeCurlRequest
* Update Github actions in back-end

## January 10, 2023
**New Features**
* Separate keywords and custom metadata in the public archive file viewer

**Process**
* Returns a JWT for future use a proof of authentication, and an auth token for use in FusionAuth MFA, from login endpoint
* Support creating tags that aren't yet used on the backend
* Create credentials in FusionAuth before creating any part of an account in Permanent
* Support v2 requests to folder deletion endpoints
* Add structure to errors from v2 requests
* Remove unnecessary CSRF tokens from v2 endpoint responses
* Update dependencies in notification-service
* Remove unused MySQL code
* Remove deprecated endpoints

# 2022

## December 15, 2022
**New Features**
* Point local instances at a shared database running in docker
* Add Dockerfile so stela can be run in its own container
* Add support for v2 requests on POST folder

**Bugfixes**
* Fix for failing functional test 
* Fix SQL syntax error in FTSFolderVOsInArchiveIdWithTags query

**Process**
* Dependency upgrades for  stela, notification-service, and upload-service

## December 8, 2022
**New Features**
* Final change password updates for IdP upgrade

**Process**
* Linting: standardize phpdoc alignment
* Dependency upgrades for web-app, upload-service, notification-service

## December 1, 2022
**New Features**
* Prompt for MFA code when changing password on an account with MFA enabled
* Return trust token from `auth/verify` endpoint

**Bugfixes**
* Center banner images on public gallery
* Wrap tags and custom metadata properly

**Process**
* Separate FusionAuth account creation from Permanent account creation
* Add upload-service to docker-compose stac
* Add static IPs to SFTP deployments


## November 22, 2022
**New Features**
* SFTP service deployed

**Bugfixes**
* Move and copy work as expected for shared items

**Process**
* Deprecate unused endpoints
* Linting: Enforce ordered imports
* Update web-app dependency
* Use new SSH port

## November 9, 2022
**New Features**
* Updated custom metadata UI in archive manager

## November 3, 2022
**Bugfixes**
* Fix bug handling hanging separators on search queries
* Disable folder thumbnails in archive manager

**Process**
* Delete MySQL tests
* Update `/share/generateShareLink` endpoint to allow caller to set defaultAccessRole

**New Features**
* Show reCAPTCHA before verifying phone numbers
* Add `/tag/getTagsByArchiveAndType` endpoint
* Add functionality to send a different welcome email for a specific invitation code

## October 25, 2022
**Bugfixes**
* Donation form accepts two entries in a row
* Send share activity emails as designed
* Return certain booleans as integers, for backwards compatibility
* Fix owner permissions on all uploads to a shared folder

**Process**
* Use a PostgreSQL database instead of MySQL
* Linting: no spaces before commas in arrays

## October 18, 2022
**Bugfixes**
* Fix a bug that caused errors viewing imported FamilySearch memories
* Fix a bug that caused errors opening public folders

**Process**
* Remove sensitive data from error objects so the useful parts of those objects can be freely returned to the caller
* Activate downtime notice banner for next week's database migration

## October 13, 2022
**New features**
* New design for banner on share preview page

**Bugfixes**
* Fix DateTimeHelper error
* Fix bugs with processing invitations

**Process**
* Linting and code readability: remove unnecessary curly braces
* Delete more deprecated endpoints

## October 6, 2022
**Process**
* Rename /myfiles url to /private
* Optimize folder opening endpoints
* Allow 3 attempts at entering the MFA code
* Linting and code readability: improve RecordDAO class, remove unnecessary parentheses
* Extend private thumbnail CDN life to 6 months
* Deprecate unused notify endpoint
* Handle illegal characters in `downloadName` for SFTP

**Bugfixes**
* Make it possible to move folders containing folders

**New features**
* Allow users to hide the "Download" button on files in their public archives

## September 21, 2022
**Process**
* Activate and enforce a PHP linting rule to forbid redundant PHP doc tags
* Update `jose` from 2.0.5 to 2.0.6 in `notification-service`

**Bugfixes**
* Fix login page so it correctly autofills emails when "Remember Me" checkbox has been clicked
* Fix upload logic to allow users whose accounts are out of storage to still upload to nonprofit archives

**New features**
* Replace banner instructing users who are not logged in on the share preview page how to proceed with new modal

## September 14, 2022
**Process:**
* Linting: no singleline whitespace before semicolons, no multiline whitespace around double arrow
* Remove deprecated endpoints
* Dependency updates for web-app

## September 7, 2022
**Process:**
* Run a local instance of the app on either Postgres or MySQL
* Run tests in CI on PostgreSQL and MySQL
* Address bugs found during testing on PostgreSQL: syntax, remove getColumnMeta calls, change getter/setter format for the FS connection, order query responses
* Linting: forbid empty comments, no leading import slash
* Stop running migrations on dev and staging in preparation to move to PostgreSQL
* Upgrade to Angular 13

**New Features:**
* Notify people that they can download our app when they're using a mobile web browser on either Android or iOS

## August 23, 2022
**Process:**
* Activate and enforce three new PHP linting rules: `native_function_casing`, `native_function_type_declaration_casing`, and `new_with_braces`
* Delete unused frontend components
* Add SQL linting
* Fix broken tags tests in `web-app` and broken account deletion tests in `back-end`

**New Features:**
* Recalculate downloadName when folders or records move to avoid duplicate download paths
* Update DB interactions to be compatible with both MySQL and PostgreSQL (in preparation for migration to PostgreSQL)

## August 17, 2022
**Process:**
* Add new `/gallery` path to web-app
* Add support for v2 requests to get records
* Activate and enforce two new PHP linting rules: `lowercase_keywords` and `method_argument_space`
* Update getWithChildren to v2

**Bugfixes:**
* Remove the worst back-end unit test side effects
* Treat all soffice error codes as errors (not just 1)
* Public Gallery Landing page bugs: Fix environment detection and specific archiveNbr


**New Features:**
* Add initial static Public Gallery Landing page

## August 11, 2022
**Process:**
- Add migration script to vcs
- Remove unused "recent share activity" endpoint

**Bugfixes:**
- Fix broken share preview
- Show less information in errors

## August 4, 2022
**Process:**
- Update `web-app` to stop using deprecated syntax for division

**Bugfixes:**
- Fix handling of default archive for accounts opened via invitation

## July 28, 2022
**Process:**
- Activate and enforce indentation_type linting rule
- Update how database connection configuration is stored
- Use [currently maintained fork of vis-timeline](https://github.com/PermanentOrg/vis-timeline)
- Upgrade to Angular 12

## July 21, 2022
**Process:**
- Add support for json_encode
- New linting rules: class_definition, concat_space, include, increment_style
- Dependency updates for upload-service and notification-service
- Drop unused index on `text_data.valueText`

**Bugfixes:**
- Correctly set db floats to floats in the code

**New Features:**
- Add `downloadName` when a file is uploaded or displayName is changed

## July 7, 2022
**Process:**
- Refactor DB credentials to allow separate credentials in each environment
- Activate linting rule to enforce whitespace between method definitions
- Update getRoot endpoint to support v2 request/responses

**Bugfixes:**
- Fix bug that prevented users from importing up to a full 8 generations of family from FamilySearch
- Redeploy mysqli -> PDO switchover, with fix for the bug that caused ints to become strings in certain API responses

## June 30, 2022
**Process:**
- Update linter to enforce spaces before a cast
- Replace mysqli with PDO
- Dependency updates on upload-service

## June 22, 2022
**Process**
- Add downloadNameOk property to Folders and Records
- Upgrade Prettier
- Modify linting rules
- Build and use local Docker image in CI

## June 15, 2022
**Process**
- Add downloadNameOk field to folder & record tables
- Format and simplify folder sorting SQL
- Support parameters to archive root queries
- Stop using database name in queries
- Activate and enforce binary_operator_spaces linting rule
- Activate and enforce array_syntax linting rule
- Remove CleanupBadUploads task
- Remove the old directives code
- Remove references to directives
- Deactivate cleanup-bad-uploads cron job

**Bugfixes**
- Curators should not be able to move or copy to public folder


## June 8, 2022
**Process**
- Remove old payment endpoints (backend) and the code that used to call them (webapp)
- Start removing the old Directives code
- Add a node version for `prettier`
- Drop now-unused tables for removed third-party integrations
- Remove database transactions from account space updates
- Linting: enforce no-unused-imports rule

## May 31, 2022
**Process**
- Deprecate billing endpoints
- Upgrade Sentry to v3.5.0
- Allow uploading PHP packages to S3 manually
- Narrow type of argument to SelectVO methods
- Add bcmath for better money calculation
- Mark internal MysqlDB methods as private
- Include more detail in Sentry environment name
- Do not call execute before GetVO/GetVOs
- Install Prettier
- Code Removal: Remove unused GLYPHICONS font, Remove unused argument to MysqlDB::GetVOs, Remove needless broken Facebook lookup on delete, Remove never-used method BaseVO::FillRawByArray, Remove unused endpoint /api/folder/getfoldersizes, Remove unused endpoint /api/archive_nbr/delete

**New Features**
- Improvements to Left Side Menu
- Public download toggle (backend component)
- Mobile donations (backend component)

## May 25, 2022
**Process**
- Code removal: Donor level, Unnecessary count implementation, unused share methods, unused notification methods, MySQL socket connection option, folder hard delete method. 
- Refactor GetMinMaxDTForFolder to use FetchResult.
- Refactor tag link,share deletion, record, folder link deletion, directive deletion, directive deletion,  folder size deletion, uberDeleteEverything to use Exec.
- Reformat core database files
- Wait for MySQL to start before running tests.
- Show warning in app about scheduled downtime.
- Split linters into parallel jobs and add Prettier.
- Forbid spaces around offset braces. 

**Bugfixes**
- Check archivelist is empty before running account Engagement task

## May 18, 2022
**Process**
- Code removal: unused methods from BaseDAO, PDF content-type script, captcha message, captcha code, stream thumbnail API, unused arguments to BaseDAO methods, unused methods in MysqlDB, unused, misnamed loadpreference script, unused archive search endpoint, unused profile code, DAO host override constructor argument, unused method BaseDB::NoSingleton, unused arguments from SelectVOsBySql, unused task throttle methods, unused connector methods, daily Facebook task, unused Facebook controller, facebook bulk import, daily Facebook retrieve task
- Linting updates: Use lowercase for PHP language constants,install PHP linting tooling, forbid whitespace around object operators
- Fix ApiException namespace
- Reformat calls to SelectVOsBySql
- Refactor access queries to use Exec
- Unmark /api/archive/getbyarchiveid as deprecated
- Add Liam's SSH Key

**Bugfixes**
- Fix session cookie authentication

## May 5, 2022
**Process**
- Code removal: record methods, unused method SortFolderVO.

**Bugfixes**
- Fixing insecurity in record delete.
- Stop adding people to all-user list.

## May 5, 2022
**Process**
- Code removal: unused timeline endpoint

**Bugfixes**
- Fix insecure shared folder move
- Remove unnecessary access check to enable new onboarding on mobile

## May 3, 2022
**Process**
- Code removal : record methods, various unused code, unused data_size constants, unused search, /search/record endpoint
- Use colon after switch case labels
- Deprecate unused search endpoints

**Bugfixes**
- Fix insecure search

## April 28, 2022
**Process**
- Remove unused code: Unused activity methods, account methods, old MFA code, archive endpoints, FusionAuth feature flag, archive methods, record endpoints, record methods, batch constants
- Deprecate unused endpoints for: archive, folder, archive_nbr controller
- PHP Linting Fixes: Forbid PHP closing tag, Upgrade PHP-CS-Fixer
- Remove parameters to getAllArchives
- Add path to deeplink to public files on mobile
- Upgrade Sentry to 3.4.0
- Install PostgreSQL driver
- Upgrade from Angular 10 to Angular 11

**Bugfixes**
- Fix publish URLs with invalid dates
- Show permissions error before adding members to archive
- Fix overlap between upload progress modal and zoho widget

## April 13, 2022
**Process**
- Remove unused code: token verification, dependencies, CURL helpers
- Use exit instead of die everywhere
- Use request in route handlers

**New Features**
- Change language on share links when autoapprove is on to say "Accept Share" instead of "Request Access"

## April 7, 2022
**Process**
- Remove unused "minor" functionality
- Remove additional unused code
- Use `include` instead of `require` in PHP autoloader
- Use [Illuminate/Http/Request](https://laravel.com/api/5.8/Illuminate/Http/Request.html) for request processing
- Switch new onboarding flow chance to 100%

**Bugfixes**
- Fix back end unit tests
- Update PDF content-type script to ignore error status
- Fix sentry-cli actions in web-app

## March 31, 2022
**Process**
- Remove unused code
- Remove CSRF restrictions for OAuth flow

## March 22, 2022
**Process**
- Remove unused code.
- Change default settings for share links.

## March 16, 2022
**Process**
- Update MySQL public key
- Add extension helpers for dedupe work
- Update Mailchimp key

**Bugfixes**
- Wording change on share links

## March 10, 2022
**Process**
- Point to database cluster instead of separate read/write hosts

**Bugfixes**
- Metadata tags enhanced to accommodate the new manage tag feature

## March 9, 2022
**Bugfixes**
- Dynamic dates on cards used for unit test and code pointing to correct the Stripe exception
- Web-app dependabots

**Process**
- Added downloadName field on record & folder tables(https://github.com/PermanentOrg/back-end/pull/37)
- Added the downloadName prop to the concerned VOs with their getters and setters(https://github.com/PermanentOrg/back-end/pull/38)

## March 2, 2022
**Bugfixes**
- [Fix verify email & phone number](https://github.com/PermanentOrg/web-app/pull/103)

## March 1, 2022
**New Features**
- Enable A/B testing for the new onboarding flow.

## February 24, 2022
**New Features**
- Prepare front-end changes for the new onboarding flow, but do not enable it yet: [part 1](https://github.com/PermanentOrg/web-app/pull/96), [part 2](https://github.com/PermanentOrg/web-app/pull/98), [part 3](https://github.com/PermanentOrg/web-app/pull/99)
- Support [GEDCOM](https://gedcom.io/) files

**Process**
- Remove some unused API endpoints
- Include more request context in Sentry errors
- Add additional linting to PHP code

## February 17, 2022
**New Features**
- Add column to store whether a user went through the old or new onboarding flow
- Add server changes for the new onboarding flow

**Process**
- Mark some endpoints deprecated
- Remove unused table

## February 15, 2022
**Bugfixes**
- Change default error text

**Process**
- Remove some unused code for global tags
- Remove unused "nonowner" role on front and back end
- Fix docs for getShares endpoint

## February 9, 2022
**New Features**
- Managers can manage tags but curators cannot

**Bugfixes**
- Curators can no longer invite members to archives
- Check access to file before allowing a user to set it as their profile banner

**Process**   
- Web-app dependency updates

## February 1, 2022
**New Features**
- Tags are now local to an archive
- Tags are editable and deletable

## January 12, 2022
**Bugfixes**
- Fix wording on unshare modal
- Make newlines display properly on archive description

# 2021

## December 22, 2021
**Bugfixes**
- Show pointer cursor on all options in top right menu in web-app.
- Allow an empty archive profile to be set to private.

**Process**
- Rotate Etherpad token.
- Clean up some comments in back-end codebase.

## December 20, 2021
**Infrastructure**
- Added an additional task-runner to the production deployment, and the ability to spin up more in the future.

## December 16, 2021
**Bugfixes**
- Update verification message to say that the code may be sent to email or phone

**Process**
- Fix web-app unit tests and whitespace
- Remove deprecated taskrunner tasks
- Improve linting on backend and node-sdk
- Move per-minute cronjobs to a new file
- Redirect root to /app for local development environments

## December 9, 2021
**Bugfixes**
- Fix MFA login for members with capital letters in their email address

**Process**
- [Upgrade aws-sdk](https://github.com/PermanentOrg/upload-service/pull/43)

## December 8, 2021
**Process**
- Add shared secret for Etherpad plugin in prod. 
- Add database migration to create downloadFileName field in the record table. 
- Document updated verification code settings. 
- Configure new relic about transaction.
- Add pub ssh key for fenn-cs.

## December 2, 2021
**Process**
- Upgrade [hosted-git-info](https://github.com/PermanentOrg/web-app/pull/75) on web-app.
- Remove user e-mail address from Sentry logging.
- Use [FontAwesome](https://github.com/FortAwesome/Font-Awesome) for displaying the default thumbnail for ZIP files in the web-app.
- Migrated back end repository from Bitbucket to Github.

## November 23, 2021
**Process**
- Allow authentication via OAuth 2.0 tokens
- Correctly set content-type in S3 for large files

## November 18, 2021
**Process**
- Use [FusionAuth](https://fusionauth.io) in production! This is the first step towards enabling several important use cases, including better partner integrations and more secure authentication options.

## November 17, 2021
**Process**
- Dependency upgrades on web-app:
  - [ssri](https://github.com/PermanentOrg/web-app/pull/73)
  - [handlebars](https://github.com/PermanentOrg/web-app/pull/74)
- Start using FusionAuth in dev; coming soon in production

## November 11, 2021
**Process**
- Dependency upgrades on web-app.
- Install Jest as dependency of web-app.
- Add client code for calling new tag endpoints in web-app.
- Disable Angular CLI Analytics.

**Bugfixes**
- Generate the proper link when using the "Publish" functionality.
- Allow user to share to an archive that they are a member of
- Filtering of e-mails moved to query.

## October 28, 2021
**Process**
- Upgrade project requirements
- Firebase hosting setup
- Remove wordpress

**Bugfixes**
- User shouldn't be allowed to share to self.
- Remove unused /api/auth/signup endpoint

## October 20, 2021
**Process**
- Run database migrations on deploy.
- Run migration on CI.
- Functional test runs on deployment.
- Upgrade ubuntu images used for image builds and code deploys.
- Google API Key rotation in backend.
- Remove needless cacert.pem.

**Bugfixes**
- Work around missing nodejs bug.

## October 13, 2021
**Process**
- Refactor to prepare for OAuth.
- Remove empty sessionId from request and response.
- Bump tmpl from 1.0.4 to 1.0.5.
- Gmaps api key rotation.

**New Features**
- Fullscreen metadata editor.
- Onboarding page

## October 5, 2021
**Process**
- Remove unused database table columns.
- Back end now stops sending Session ID in responses.
- Remove unusued fields from AccountVO in web-app.
- Adjust universal links file for iOS to support web credentials and narrow scope of app.

**New Features**
- Add endpoint for deleting tags.

**Bugfixes**
- Properly show files that have just been copied into the currently open folder.
- Fix issue with setting end dates on certain files.
- Properly show the UI is loading when trying to navigate to a folder that hasn't loaded properly yet.

## September 21, 2021
**Process**
- Upgrade composer version.
- Clean up unused back end session code.
- Ignore sessionId value on API responses.
- Add additional data to share notifications.

**Bugfixes**
- Hide files when they are moved out of the current folder.

## September 8, 2021
**Process**
- Sentry reports.
- Bump path-parse from 1.0.6 to 1.0.7.
- Endpoint tag/delete renamed to tag/deleteTagLink.

## August 25, 2021
**Process**
- API key is no longer part of our API requests.
- Updates CSS for various components.

## August 17, 2021
**Process**
- Improve error reporting around claiming storage.
- [Add New Relic PHP agent to the back end](https://github.com/PermanentOrg/infrastructure/pull/59).
- Fix source code formatting in back end.

## August 12, 2021
**New Features**
- Add endpoint for editing tags.
- Add Zoho widget to the web app.
- Folder thumbnails are now cached after they are first loaded in web app.

**Process**
- Update endpoint for fetching tags owned by an archive.

## August 5, 2021
**Process**
- Deploy security updates to donations-firebase application
- Supporting work on account/archive separation

**Bugfixes**
- Use the more-common "sync" spelling, rather than "synch"

## July 29, 2021
**Bugfixes**
- Fix the "Get Link" button on records that are inside a folder in the public workspace.

**Process**
- Remove unused dependency in back end.
- Add New Relic browser agent to front end.

## July 22, 2021
**Bugfixes**
- Remove a handful of duplicate applied tags, and prevent future duplications
- Copying a folder or a record that has tags applied will now apply tags to the newly created copy
- Clean up the Internet Archive section of the publish dialog box, and [document the process of publishing to the Internet Archive](https://desk.zoho.com/portal/permanent/en/kb/articles/publishing-to-the-internet-archive)

## July 15, 2021
**Process**
- Rotate Stripe API keys
- Deploy security updates to donations-firebase application

## July 13, 2021
**Process**
- Backend migration
- Removed Notification feature flag.
- Always include upload filename in getLeanItems

## July 8, 2021
**New Features**
- Add download button to public gallery items

## July 7, 2021
**Bugfixes**
- Clarify help text on account deletion dialog
- Clarify help text on [FamilySearch integration](https://desk.zoho.com/portal/permanent/en/kb/articles/import-persons-memories-familysearch)
- Improve handling of invalid invitation codes during account signup

**Process**
- Supporting work on improving tags
- Add additional linting to PHP code
- Remove some unused code

## June 16, 2021
**Mobile app support**
- Notification service is turned on in prod

**Bugfixes**
- Update command for running phplint
- Remove getByArchiveNbr from the front end completely

## June 15, 2021
**Mobile app support**
- Add a file to support [universal links on iOS](https://developer.apple.com/library/archive/documentation/General/Conceptual/AppSearch/UniversalLinks.html) in production ([infrastructure#57](https://github.com/PermanentOrg/infrastructure/pull/57))
- Add credentials for the production notification-service to send push notifications via Firebase

## June 10, 2021
**New Features**
- Allow move to Public and top of My Files
- Pass invitation codes in URL params
- Improved communication with [node-sdk](https://github.com/PermanentOrg/node-sdk/); get archive from session

**Mobile app support**
- Delete device tokens
- Add notification for share invitation acceptance

**Bugfixes**
- Allow different archives to be open in different browser tabs

**Process**
- Remove in-house error logging, and exclusively use Sentry
- Remove unused code
- Dependency upgrades

## May 20, 2021
**New Features**
- Show thumbnails for the folders on public gallery pages.

**Mobile app support**
- Add more information to the push notification sent on request access to a share link
- Add a file to support [universal links on iOS](https://developer.apple.com/library/archive/documentation/General/Conceptual/AppSearch/UniversalLinks.html) in staging ([infrastructure#56](https://github.com/PermanentOrg/infrastructure/pull/56))
- Send notifications as both Android and iOS expect ([notification-service#35](https://github.com/PermanentOrg/notification-service/pull/35))
- Add a notification for "share invitation acceptance"

## May 18, 2021
**New Features**
- Mobile push notification improvements: send notification on request access to a share link, add names to notifications, and send a notification for accepting an invitation to an archive

**Process**
- Add the mutable content header for mobile push notifications so iOS can compose a notification from data before displaying it to the user

## May 11, 2021
**Bugfixes**
- Zoho integration reconnected
- Re-enable exiftool

**Process**
- Add logging for microservices (notification and upload)

## May 6, 2021
**Bugfixes**
- Login from share link works correctly

**Process**
- Notifications can send to Firebase Console, but still only do so in staging

## May 5, 2021
**New Features**
- Disable Facebook integration and link to explanatory blog post

**Process**
- Add initial linting to PHP code

**Bugfixes**
- Check for null items on the Shares page

## May 4, 2021
**New Features**
- Add API-side code to send push notification after a new share

## April 26, 2021
**Bugfixes**
- Temporarily disable exiftool use.

**New Features**
- Register device token for notification service.

## April 13, 2021
**Bugfixes**
- Always return location latitude and longitude as floats, never strings

**Process**
- Remove outdated and unused device endpoints (to be replaced by the [new notification service](https://github.com/PermanentOrg/notification-service/))
- Don't alert when a *local* disk is full

## March 22, 2021
**New Features**
- Save metadata as different tag types (e.g. type "medium" and name "film")

## March 8, 2021


**Bugfixes**
- Account deletion failing issue is fixed.


## March 1, 2021
**New Features**
- Add an internal alert for large numbers of accounts created within an hour

**Bugfixes**
- Replace the Internet Archive integration!  Members can now choose to publish files or folders to the Internet Archive in addition to their public Permanent gallery.

**Process**
- Unified back end repositories

## Feb 22, 2021
**New Features**
- Create new notifications for importing from FamilySearch and uploading to FamilySearch
- Add a direct link to the FamilySearch folder on the left side menu (if the archive was created by FamilySearch import)
- Allow tags that differ only by case
- On download, give a file its original filename

**Bugfixes**
- Make link to verify email work in the email sent to users

## Feb 09, 2021
**New Features**
- New upload service  with the client uploading files directly to S3. 

# 2020

## Dec 16, 2020
**Bugfix**
- Stream remote file contents directly to disk instead of reading the whole file into memory and then writing to disk
- Update system check to work with new network layout and new hostnames

**Deprecation**
- Remove the last of the unused Vault code

## Dec 10, 2020

**Security**
- Upgraded operation system, OS packages, and PHP version
- Upgraded PHP libraries
- Rotate Stripe and Mandrill secret keys

**Bugfix**
- Remove check for same destination on record copy
- Clean up routing logic

**New Features**
- Sentry error logging
- New upload service endpoints

**Deprecation**
- Remove defunct reprocessing scripts and constants

## Dec 8, 2020

**New Features**
- Simplified design for Milestones on public profiles

**Bugfix**
- Use plain `date` strings instead of `datetime` when appropriate while editing dates on profiles 

## Nov 23, 2020

**Bugfix**
- Dates for files without EXIF metadata now correctly use the `last modified` file date supplied by the user's browser

## Nov 20, 2020

**New Features**
- Manager role for archive members
- Load PDF version of all files categorized as `Document` to enable full browsing
- Enable auto-approve feature for archives requesting access to share links
- Improved date picker year selection

**Bugfix**
- Fix bug preventing certain PDF documents from loading embedded viewer 
- Share access requests would be hidden in share dialog for items with no existing shares present
- Re-add `process-daemon` to taskrunner. Turns out we need it for uploads from URLs.

## Nov 16, 2020
**Deprecation**
- Remove `process-daemon` from taskrunner
- Remove `queue-daemon` from production
- Remove `resubmit-unprocessed-records` job from cron and taskrunner

**Security**
- Rotate and better segment all AWS access keys

## Nov 4, 2020
**Bugfix**
- Replace corrupted emailconverter jar with [newer, upgraded jar](https://github.com/nickrussler/email-to-pdf-converter/releases/tag/2.5.1).
- Previously-invited users can now sign-up without the invite code

## Oct 26, 2020
**Bugfix**
- Fix system monitors

## Oct 21, 2020
**New Feature**
- Home page redesign

## Oct 20, 2020
**Deprecation**
- Remove code for deprecated connectors: Dropbox, Box, GDrive
- Remove code related to Phase1 pledges

**Bugfix**
- Rename production deployment path to "prod" on S3

## Oct 13, 2020
**Bugfix**
- Upgraded installed version of Imagemagick to 7.0.8-8 to support HEIC files

## Oct 8, 2020
**New Features**
- New public archive and public profile design
- New grid view design

## Oct 5, 2020
**New Features**
- New archive sharing design and user flow
  - share link
  - share by relationship
  - share invitation
- Pledges turn into donations, e.g. charged immediately instead of when a target amount of money has been pledged
  - Inline donation flow

**Deprecation**
- Permanently deprecate old `web-client` frontend in favor of newer `mdot` frontend
- Permanently deprecate `files` from application and deployment

## Sept 21, 2020
**Bug Fixes**
- Fix geocoding on file upload for files with geolocation information