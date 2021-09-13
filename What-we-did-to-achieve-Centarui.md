This might be deleted in the future. For now, this page works to archive some useful notes for what we did to make Centauri usable with our current technologies.

- Created a project with Snowpack TypeScript React
- Added the functions under /src/functions/*.tsx
- For now, functions needs to be compiled with Snowpack before deploying it
- Added netlify.toml with functions pointing to /build/dist/functions, we might need to create a later script for make it usable on the CI
- 