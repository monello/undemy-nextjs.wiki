## Reserved Filenames
### `page.tsx` 
- When this file is inside a folder it signifies to NextJs that this folder represents a route.
- You can have nested paths by craeting nested folders, as long as each path contains a `page.tsx`
- The layout file in the top-most folder will apply to all the paths nested under it, unless one of theose have their own `layout.tsx`file
- The top-most layout file most render an `<html></html>` set of tags to set up the main layout of the app/website.

#### Example commits
* [New route using folder an page.tsx](https://github.com/monello/undemy-nextjs/commit/95f54856af4990f257f9e7649efb69f34c73d2f0)

### `layout.tsx` 
- This files is used as a warpepr and is supposed to be used just for layout of th page - separation of concerns
- Each application needs at least 1 layotu file in the root of the project.

### `ìcon.png`
- When there is an icon file in the roor `app` folder that will be used as the favicon.

# From the course Resources

## Reserved Filenames
As you already learned, there are some reserved filenames when working with NextJS.

Important: These filenames are only reserved when creating them inside of the `app/` folder (or any subfolder). Outside of the `app/` folder, these filenames are not treated in any special way.

Here's a list of reserved filenames in NextJS - you'll, of course, learn about the important ones throughout this section:

`page.js` => Create a new page (e.g., `app/about/page.js` creates a `<your-domain>/about` page)

`layout.js` => Create a new layout that wraps sibling and nested pages

`not-found.js` => Fallback page for "Not Found" errors (thrown by sibling or nested pages or layouts)

`error.js` => Fallback page for other errors (thrown by sibling pages or nested pages or layouts)

`loading.js` => Fallback page which is shown whilst sibling or nested pages (or layouts) are fetching data

`route.js` => Allows you to create an API route (i.e., a page which does NOT return JSX code but instead data, e.g., in the JSON format)

You also find a list with all supported filenames & detailed explanations in the official docs: https://nextjs.org/docs/app/api-reference/file-conventions