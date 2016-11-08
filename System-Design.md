Major components:

- Some kind of timer (Function?) that places a `RefreshCatalogRequest` message in the `refresh-catalog` queue.
- A Function that receives `RefreshCatalogRequest` messages from the `refresh-catalog` queue, and asynchronously enumerates the packages in the NuGet.org catalog:
  - If the package catalog metadata indicates it is not compatible with `netstandard`, then ignore it and go to the next one.
  - If the package (Id, Version) is already in our `packages` table, then stop.
  - Put an `IndexPackageRequest` message in the `process-package` queue for that (Id, Version).
  - Upsert the (Id, PreviewFlag) entry in the `Packages` table (writing Version, Processed=false).
- A Function that receives `IndexPackageRequest` messages from the `process-package` queue, and does:
  - Download the NuGet package.
  - Extract all public types for the various `netstandard` targets.
  - Insert these types into the search index.
  - Mark the package as processed in the `packages` table.
- Front-end UI
  - Purely client-side tech; hosted statically in GHPages.
  - React

Storage requirements:

- The Azure Search index (obviously).
  - This will be expensive to reindex (both for our service and NuGet), so do our absolute best to avoid reindexing.
- Queues: `refresh-catalog`, `process-package`.
  - These will almost always be empty.
- Tables: `Packages`.
  - One row per indexed package (Id, PreviewFlag), so not very big.

Future directions:

- One of the weight terms in the search index is download count, which changes after the fact. We should periodically refresh download counts.

Open questions:

- When comparing NuGet packages, Ids should be case-insensitive. Same for Version?
- What's the most efficient way to refresh download counts for a set of packages?
