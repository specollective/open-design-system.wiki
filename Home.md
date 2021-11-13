# Welcome to the open-design-system wiki!
🚧 This is under regular development. This info may spin off into separate pages in the future 🚧

## Development practices
> 11.13.2021:
> - When working on any future changes, branch off of `dev`
>
> ### Pull Requests
> - All PRs will be off of the `dev` branch pending review for production
> - Final commits to your PR branch should include `patch` in the description:
>   - `git commit -m "patch: did this thing to completion"`
>   - `patch` indicates version changes `0.0.x`
> - When merging `dev` with `main`, use either `minor` or `major` in the commit message:
>   - `minor` indicates version changes `0.x.0`
>   - `major` indicates version changes `x.0.0`
>
> ### Temp:
>   - before pushing your local branch up run:
>     - `npm run build` 
