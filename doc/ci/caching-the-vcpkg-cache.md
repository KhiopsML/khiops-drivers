# CI - Caching the vcpkg cache

This document explains why and how we cache the vcpkg cache in CI.

## Why?

Caching the vcpkg cache enables faster workflows because it either eliminates altogether the need to compile the dependencies or it reduces the number of dependencies that have to be compiled.

It has been observed that the duration of the compilation of the dependencies of one driver is about 5-10 minutes.
For a job executing on a large matrix of more than 20 combinations, resulting in more than 20 instances of this job, the saved time is more than 5-10 minutes.
This is because, on the free plan, GitHub limits the number of simulateneous job runs to 20, so some job instances would have to wait for one of the 20 runners to be available.

For a basic example, let us say that our job has a matrix of 40 combinations and that each instance of that job has an execution time of 10 minutes.
Let us say that in these 10 minutes, the vcpkg bootstrapping, that includes the compilation of the dependencies, lasts 7 minutes.
The first 20 instances would all end at the same time, so the remaining 20 instances would also all start and end simultaneously.
In this case, by caching the vcpkg cache, we would save 2 x 7 = 14 minutes on this job (let us say that the cache restoring operation is instantaneous for simplicity).

## How?

> **Note:**
> Some elements in this section, such as the main cache key and the restore keys, may be obsolete.
> Even in this case, this section would still be relevant because it may help the reader to understand how the GitHub cache mecanism works, and how we can choose the main key and the restore keys to achieve a specific caching strategy.

It is important to remember that, what we are caching in this action, is actually already a cache.
This is why it is not that important to track every environment or configuration variable in order to avoid fetching the wrong dependency binaries: it is already managed by vcpkg.

However, having cache entries as close as possible to our current environment and configuration is better, since it means that fewer dependency libraries may need to be compiled.
Therefore, we keep track of the driver and the OS.

For each driver-OS pair, we save the vcpkg cache into cache max once per hour.
This avoids to save the vcpkg cache data each time this workflow is executed for the same driver-OS pair.
Additionally, we know that, for one driver-OS pair, we will save the vcpkg cache to cache once for the hour of this workflow run.
This keeps the cache up-to-date so that we do not only keep one cache entry (for one driver-OS pair) that may be three-year old and obsolete (for example if the vcpkg submodule now points to a newer commit with updated dependency libraries).

The vcpkg caches contained in the cache entries then should normally grow as we fetch them as fallbacks (that is, the cache entry of the current hour for the current driver-OS pair is missing).
This is because we fetch a fallback cache entry for our driver-OS pair, we compile the dependencies that need to be compiled (new dependencies) or recompiled (new configuration), and we contribute back by saving this new, larger vcpkg cache, to the cache with the driver-OS pair and the current hour as the cache entry identifier (key).

There are multiple restore keys, that are cache key prefixes, and that are processed in order.

### Examples

Let's say that the current job is about the GCS driver, and is running on Ubuntu 26.04 (AMD64), on the first day of December of year 2026, at 02:48 PM UTC (14:48 UTC).

1. We look for a cache entry with key `vcpkg-cache--gcs--ubuntu-26.04--2026-12-01:14`.
   If we find one, we fetch it.
   It is the same driver, same OS, same hour: it is very likely that this vcpkg cache already contains all the dependency binaries that we need.
   Because we found a cache entry with the right key (the main key, not just a restore key), it is a "cache hit".
   Because of that, we will not contribute back to the cache.
   Remember, it helps us avoiding to update the cache of a specific driver-OS pair more than once an hour in order to avoid that upload time.

2. If we did not find a cache entry with a key equal to our main key, we fall back to the restore keys.
   This is a "cache miss".
   This means that we will contribute back to the cache, should the job succeed.
   So, first restore key: we look for the most recent cache entry prefixed by `vcpkg-cache--gcs--ubuntu-26.04--`.
   If we find one, great, we fetch it, it is probably exactly or close to what we need, so no or few dependencies will have to be compiled.
   Then, we add a new cache entry, identified by the key `vcpkg-cache--gcs--ubuntu-26.04--2026-12-01:14` (the one that we looked for in the first place), so that every job run for the same driver-OS pair before 03:00 PM UTC (15:00 UTC) will only perform step 1 because they will use that new cache entry.

3. If we did not find a cache entry with a key starting with `vcpkg-cache--gcs--ubuntu-26.04--`, we take the next restore key, and look for the most recent cache entry identified by a key prefixed by `vcpkg-cache--gcs--`.
   We may find a cache entry with a key like `vcpkg-cache--gcs--ubuntu-24.04--2026-11-20:16`, in which case the vcpkg cache may be close enough to our needs: it is another OS but it is just another version of Ubuntu and the dependency binaries might be the same.
   If we find a cache entry for Windows, obviously, it will not be compatible at all, but at least we tried.
   In any case (of a found cache entry), we compile only what is needed, and contribute back to the cache with a new entry.

4. If we did not find a cache entry with a key starting with `vcpkg-cache--gcs--`, we take the next, and last, restore key.
   So we look for the most recent cache entry identified by a key prefixed by `vcpkg-cache--`.
   If we find one, we fetch that cache entry, we build upon it, and contribute back to the cache in case of job success.
   Because we came to use that restore key (that prefix), it means that we did not find a cache entry for the GCS driver.
   And since the drivers may reference different vcpkg commits (as Git submodules), it is likely that the cache entry we found will not be compatible at all.
   But we still try.

5. If we did not even find a cache entry with a key starting with `vcpkg-cache--`, well, it means that we never contributed to the cache.
   That is to say, our job has never succeeded, for any driver-OS pair.
   This is what happens for the first workflow run, of course.
   Anyway, this will be our first contribution to the cache, and this new entry will be identified by the key `vcpkg-cache--gcs--ubuntu-24.04--2026-11-20:16`.