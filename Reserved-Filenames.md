# My Notes

## `not-found.tsx`
- This is a custom 404 - Not found page.
- It goes in the root `app` folder to catch all not found accross the app.
- It can also go into specific pages to have more granular control, but the course has not demo'd that yet.

Example commits
* [adding a custom 404 not-found page](https://github.com/monello/undemy-nextjs/commit/de711184bbb80964618f4f8078ca5059e2426456)
* [adding a granular not-found page for slug-page - meal-details](https://github.com/monello/undemy-nextjs/commit/3c7d973481051e02a32fa6d4a7b2d4a9e97b79ab)

## `error.tsx`
- This page will automatically load when there was an error in the page where this `error.tsx` is located.
- When the page is located on the root page it will catch all errors in the app, this will however cover the enrite page, the granulare approach (as in the example commit below) will be more useful as only the part of the page that has the error will be covered by the error.

Example commits
- [demonstrating an error.tsx component- granular approach](https://github.com/monello/undemy-nextjs/commit/a3c8121a7719ca6c3ae61b804a2e1bffb59e9a56) 
- [with error param and some TS typing](https://github.com/monello/undemy-nextjs/commit/66fce19bd355f8fdd528ba2921311d3acb0d290c)

## `loading.tsx`
- This page is automatically used if a page is loading data asynchronously

Example commits
* [adding a loading page](https://github.com/monello/undemy-nextjs/commit/b39f7779ee412d987bd2015334e1dac61c85376f)

## `page.tsx` 
- When this file is inside a folder it signifies to NextJs that this folder represents a route.
- You can have nested paths by craeting nested folders, as long as each path contains a `page.tsx`
- The layout file in the top-most folder will apply to all the paths nested under it, unless one of theose have their own `layout.tsx`file
- The top-most layout file most render an `<html></html>` set of tags to set up the main layout of the app/website.

## Example commits
* [New route using folder an page.tsx](https://github.com/monello/undemy-nextjs/commit/95f54856af4990f257f9e7649efb69f34c73d2f0)

## `layout.tsx` 
- This files is used as a warpepr and is supposed to be used just for layout of th page - separation of concerns.
- Each application needs at least 1 layout file in the root of the project.
- The root `layout.tsx` will wrap the main app component and all other nested components and other `layout.tsx`layout-files for the nested pages.
- This is why the `<html />` tags go in the top-level layout, it will be used on all the pages.
- The layouts of sub-route (pages) will be applicable only to that route and it's nested routes (pages). So for these all the layouts in the direct parent-tree all the up to the main `layout.tsx` will be used.

The reason this works this way is because each Layout file is a wrapper component, that uses the `children` prop to inject the contents of it's related page component into the layout. 
The page in turn includes all it's components, of which one is the `App` component, which in turn will include any other pages (and thrier layouts) based on the current route.

This example commit, shows that the "Meals Layout" test that is part of the `/meals` route only shows on the `meals` page and all it's sub-pages, but not on the `home` page or the `community` page. The main `layout` that takes care of the waved background image is visible on all the pages...

## Example commit

## `ìcon.png`
- When there is an icon file in the roor `app` folder that will be used as the favicon.

# Course lecturer notes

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