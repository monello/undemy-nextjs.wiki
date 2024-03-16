# NextJs Components
### Image
* https://nextjs.org/docs/pages/api-reference/components/image
* [Outputting images of unknown dimensions](https://github.com/monello/undemy-nextjs/commit/d575ed6f60fe066eb390a10f130a8b265053525a)

### Link
* https://nextjs.org/docs/pages/api-reference/components/link

# Organizing your application folders
* [Project Organization Strategies](https://nextjs.org/docs/app/building-your-application/routing/colocation#project-organization-strategies)

For the course project the `app` folder will be used only for routing components, so the general Reacat components will be located in a `components` folder on the project root

Example Commit:
* [Adding components outside the app folder](https://github.com/monello/undemy-nextjs/commit/7647366ec4cd4103e4fd2bb800c836d9cadc56ee)

# Folder/Path Alliasing
* NextJS has a feature where you can refer to the root of your project (when you do imports in your source files) using the `@` symbol.
* So `import Header from '@/components/Header` wil import the default export from a components file located at: `/components/Header.tsx`
* This is configured in the `tsconfig.json` -> "compilerOptions" > "paths" 

# Dynamic Routing
* https://nextjs.org/docs/app/building-your-application/routing/dynamic-routes
* [Adding dynamic meal pages](https://github.com/monello/undemy-nextjs/commit/d575ed6f60fe066eb390a10f130a8b265053525a)