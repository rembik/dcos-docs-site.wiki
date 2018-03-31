# Install

Requirements
- Node v8.1.2 **required**
- [make](https://www.gnu.org/software/make/) is installed und added to path ([setup for windows](http://gnuwin32.sourceforge.net/downlinks/make.php))
- [sed](https://www.gnu.org/software/sed/) is installed und added to path ([setup for Windows](http://sourceforge.net/projects/gnuwin32/files//sed/4.2.1/sed-4.2.1-setup.exe/download))

Install packages

```
npm install
```

# Build & Hot Reload

1. If you have changed any API YAML files, delete the `build-ngindox` and `build-swagger` folders.

1. Run `make build-api`

2. Run `npm run dev` (scripts require Node version to be 8.1.2 exactly - higher versions do not work)

     Environment Variables

     - `GIT_BRANCH` (String) Specifies a branch to point contribute link to on docs.

3. Go to `localhost:3000`

Changes made to files in `./pages` will trigger a rebuild

# Testing changes to documentation for an unreleased version of DC/OS

Pages in the `pages/` directory are included in the built documentation & now include the current unreleased version of DC/OS (that being 1.11).
At the time of writing, this means that the repository looks like the following:

```
pages/1.11/
pages/1.10/
pages/1.9/
pages/1.8/
pages/1.7/
```

If you want to test changes to 1.11, the workflow is no different than that of locally building as mentioned above:

```sh
rm -rf build-ngindox/ build-swagger/
make build-api
npm run dev
```

Go to `localhost:3000/1.11` to view your changes. You won't be able to see the link to the 1.11 documentation on the sidebar as it is intentionally hidden.

# Rendering a subset of the site

If you are just working on one or two pages on the site, you can restrict rendering to just that subset. Doing this saves a lot of time on regenerating the site, allowing for faster turnaround when testing your changes.

To do this, specify a `RENDER_PATH_PATTERN` environment variable when generating the site. For example, to render only the pages under `services/myservice/1.2.3/`, you could do the following:
```
RENDER_PATH_PATTERN=services/myservice/1.2.3/** npm run dev
```

Once the site is up, you will then need to navigate directly to your rendered pages. For example, in the above case you'd want to manually go directly to `localhost:3000/services/myservice/1.2.3/`. Pages outside of the `RENDER_PATH_PATTERN` will not be available.