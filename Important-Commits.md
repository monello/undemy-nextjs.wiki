## Reserved file-names
### `page.tsx` 
- When this file is inside a folder it signifies to NextJs that this folder represents a route.
- You can have nested paths by craeting nested folders, as long as each path contains a `page.tsx`
- The layout file in the top-most folder will apply to all the paths nested under it, unless one of theose have their own `layout.tsx`file
- The top-most layout file most render an `<html></html>` set of tags to set up the main layout of the app/website.

### `layout.tsx` 
- This files is used as a warpepr and is supposed to be used just for layout of th page - separation of concerns
- Each application needs at least 1 layotu file in the root of the project.

### `ìcon.png`
- When there is an icon file in the roor `app` folder that will be used as the favicon.

## File-system based routing

* [New route using folder an page.tsx](https://github.com/monello/undemy-nextjs/commit/95f54856af4990f257f9e7649efb69f34c73d2f0)


## Navigation
* [Using the `<Link />` component](https://github.com/monello/undemy-nextjs/commit/1e81a5102bf67e4d2a96cb3f87e7fdf2fd0a247b)