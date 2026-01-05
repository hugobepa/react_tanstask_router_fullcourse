https://ui.shadcn.com/docs/installation/vite

1. terminal proyecto: npm create vite@latest .  
   _ react
   _ typescript-swc

2. terminal proyecto: npm install tailwindcss @tailwindcss/vite:
3. add " @import "tailwindcss" ; " y comentar o eliminar lo escrito "src\index.css":

```
@import "tailwindcss";
```

4. Add the baseUrl and paths properties to the compilerOptions "tsconfig.json":

errors:

```
The compiler option "strict" should be enabled to reduce type errors.

The compiler option "forceConsistentCasingInFileNames" should be enabled to reduce issues when working with different OSes.
```

"tsconfig.json":

```
{
  "files": [],
  "references": [
    { "path": "./tsconfig.app.json" },
    { "path": "./tsconfig.node.json" }
  ],
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    },
    "strict": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

5. Add the baseUrl and paths properties to the compilerOptions "tsconfig.app.json":

error:

```
The compiler option "forceConsistentCasingInFileNames" should be enabled to reduce issues when working with different OSes.
```

"tsconfig.app.json":

```
"compilerOptions": {
    // ...
   "noUncheckedSideEffectImports": true,
  //shadcn
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    },
    "forceConsistentCasingInFileNames": true
  },
    // ...
  }
```

6. create and update "vite.config.ts":

- terminal: npm install -D @types/node

```
import path from "path"
import tailwindcss from "@tailwindcss/vite"
//import react from "@vitejs/plugin-react"
import react from "@vitejs/plugin-react-swc";
import { defineConfig } from "vite"

// https://vite.dev/config/
export default defineConfig({
  plugins: [react(), tailwindcss()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
})
```

7. install shadcn, terminal: npx shadcn@latest init

- color: neutral

8. make a test instalacion:

   - bajar se botton, terminal: npx shadcn@latest add button
   - eliminar todo lode dentro del return y poner .ir a "src\App.tsx"

   ```
    return (
    <>
      <div className="flex min-h-svh flex-col items-center justify-center">
        <Button className="bg-amber-300">Click me</Button>
      </div>
    </>
   );
   ```
