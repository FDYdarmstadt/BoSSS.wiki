Overview of BoSSS pipelines that provide CI/CD approach.

## Environment Pipeline
Pipeline to distribute new libraries to Runners.
1. Build Environment
   - Linux
   - Windows
2. Test
   - ?
3. Deploy
   - Distribute Environment: Update Runner Libraries

## Deploy Pipeline
Scheduled Pipeline that releases code and setup file on GitHub every two weeks/on demand. 
1. Build
   - Build Validation Tests
2. Test
   - Run Validation Tests
3. Compile
   - Build setup files
   - Build Handbook
3. Deploy
   - Publish public repo to GitHub
   - Publish setup file on GitHub
   - Publish HandBook ob GitHub

## Integration Pipeline
Tests day to day code changes and merges the changes into master. Triggered by Merge Requests.

1. Build
2. Test
3. Merge