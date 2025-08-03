# shadcn/ui monorepo template

This template is for creating a monorepo with shadcn/ui.

## Usage

```bash
pnpm dlx shadcn@latest init
```

## Adding components

To add components to your app, run the following command at the root of your `web` app:

```bash
pnpm dlx shadcn@latest add button -c apps/web
```

This will place the ui components in the `packages/ui/src/components` directory.

## Tailwind

Your `tailwind.config.ts` and `globals.css` are already set up to use the components from the `ui` package.

## Using components

To use the components in your app, import them from the `ui` package.

```tsx
import { Button } from "@workspace/ui/components/button"
```





<!-- For the second next.js project  -->
1. cd apps
2. npx create-next-app@latest your-new-nextjs-app --use-pnpm   ==>--use=yarn or npm 

3. or configure dependency==>
package.json==>


add this things 
{
  "dependencies": {
 
    "@workspace/ui": "workspace:*",
   
  },
  "devDependencies": {
  
    "@workspace/eslint-config": "workspace:^",
    "@workspace/typescript-config": "workspace:*",
  }
}


 and then tsconfig.json==>
 {
  "extends": "@workspace/typescript-config/nextjs.json",
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./*"],
      "@workspace/ui/*": ["../../packages/ui/src/*"]
    },
    "plugins": [
      {
        "name": "next"
      }
    ]
  },
  "include": [
    "next-env.d.ts",
    "next.config.ts",
    "**/*.ts",
    "**/*.tsx",
    ".next/types/**/*.ts"
  ],
  "exclude": ["node_modules"]
}


and 
postcss.config.mjs==>

export { default } from "@workspace/ui/postcss.config";

and add this things at the root layout import "@workspace/ui/globals.css"


then 
components.json==>


{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "new-york",
  "rsc": true,
  "tsx": true,
  "tailwind": {
    "config": "",
    "css": "../../packages/ui/src/styles/globals.css",
    "baseColor": "neutral",
    "cssVariables": true
  },
  "iconLibrary": "lucide",
  "aliases": {
    "components": "@/components",
    "hooks": "@/hooks",
    "lib": "@/lib",
    "utils": "@workspace/ui/lib/utils",
    "ui": "@workspace/ui/components"
  }
}


4. pnpm install then pnpm dev from root



============
pnpm dlx shadcn@canary add drawer ==>pnpm dlx shadcn@canary add componentName this things should to try in any of the apps who is using the shadcn and also who has components.json==> like cd your-new-nextjs-app  and then pnpm dlx shadcn@canary add drawer==>it will adding automatically inside teh packages/ui which will common folder    or some times it is not work then cd packages/ui then ==>pnpm dlx shadcn@canary add drawer.


