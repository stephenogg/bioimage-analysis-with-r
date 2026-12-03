# EBImage Package Missing in GitHub Actions - Diagnosis

## Issue Summary
The website builds successfully locally with `sandpaper::build_site()` in RStudio, but GitHub Actions deployment fails with "EBImage package missing" errors when processing `03-reading-bioimages.Rmd`.

## Root Cause Analysis

### The Problem
EBImage is a **Bioconductor package that requires compilation from source** (`NeedsCompilation: "yes"`). It has external system dependencies that must be installed before compilation:

```
Config/pak/sysreqs: "cmake libfftw3-dev make libjpeg-dev libpng-dev libtiff-dev libuv1-dev"
```

### Why It Works Locally
Your local RStudio environment likely has:
1. These system libraries already installed on your machine
2. Pre-compiled binary or cached version of EBImage

### Why It Fails in GitHub Actions
The Carpentries' Docker workflow uses a multi-stage approach:

1. **Preflight Job** - Determines if renv is needed and generates a dependency image hash
2. **Apply Cache Job** - Builds a dependency image with all R packages
3. **Build & Deploy Job** - Uses the cached dependency image to build the site

**The Issue**: When the dependency image is built, the system requirements for EBImage (libfftw3-dev, libjpeg-dev, libpng-dev, libtiff-dev) may not be properly installed or the cache doesn't include the compiled EBImage package.

## Solutions

### Option 1: Force Rebuild of Dependency Image (Quick Fix)
Trigger the "03 Maintain: Apply Package Cache" workflow manually with the `force-dependency-image-rebuild` option set to `true`. This will:
- Rebuild the Docker dependency image from scratch
- Ensure all system requirements are installed
- Recompile all packages including EBImage

Steps:
1. Go to GitHub Actions
2. Select "03 Maintain: Apply Package Cache" workflow
3. Click "Run workflow"
4. Set `force-dependency-image-rebuild` to `true`
5. Run the workflow
6. After completion, trigger "01 Maintain: Build and Deploy Site" workflow

### Option 2: Add System Requirements File (Recommended Long-term)
Create a `.github/docker/system-requirements-linux.txt` or use the Carpentries-recommended approach to explicitly declare system requirements. This ensures the dependency image includes necessary libraries.

### Option 3: Clear renv Cache
The current renv.lock file appears valid. However, if the cache is corrupted, clearing it may help:
1. Run "03 Maintain: Apply Package Cache" with `force-dependency-image-rebuild: true`
2. This will rebuild from scratch

### Option 4: Check Bioconductor Availability
Ensure the renv.lock is configured to use the correct Bioconductor repositories. The current configuration shows:
- R Version: 4.6.1
- Bioconductor Version: 3.23
- EBImage Version: 4.54.0 (from Bioconductor RELEASE_3_23)

This should be valid, but verify with:
```r
renv::status()  # Check renv status
```

## Verification Steps

1. **Local Verification**: 
   - Run `renv::restore()` in RStudio to ensure all packages are properly installed
   - Run `sandpaper::build_site()` to confirm it works locally

2. **GitHub Actions Verification**:
   - After applying a fix, monitor the workflow logs for the EBImage installation step
   - Look for lines like: "✔ EBImage 4.54.0 [compiled from source]"

## Files Involved
- `.github/workflows/docker_build_deploy.yaml` - Main build workflow
- `.github/workflows/docker_apply_cache.yaml` - Dependency image builder
- `renv.lock` - Specifies EBImage 4.54.0 as a Bioconductor dependency
- `episodes/03-reading-bioimages.Rmd` - The file requiring EBImage

## Additional Notes
- The renv.lock is well-configured and includes all necessary metadata
- The workflow infrastructure is from Carpentries and is generally reliable
- The issue is likely related to Docker layer caching rather than the renv configuration itself
