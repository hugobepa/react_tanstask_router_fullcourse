https://tanstack.com/router/latest/docs/framework/react/installation/with-vite
https://tanstack.com/router/latest/docs/framework/react/installation/manual
https://tailwindcss.com/docs/installation/using-vite

0. install vite terminal: npm create vite@latest . (react/typescript+swc)
1. install terminal: npm install @tanstack/react-router @tanstack/react-router-devtools
   npm install -D @tanstack/router-plugin
   npm install tailwindcss @tailwindcss/vite

2. add "tailwind,tanstackRouter" in "vite.config.ts":

```
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react-swc";
import tailwindcss from "@tailwindcss/vite";
import { tanstackRouter } from "@tanstack/router-plugin/vite";

// https://vite.dev/config/
export default defineConfig({
  plugins: [tanstackRouter({ target: "react" }), react(), tailwindcss()],
});
```

3. add "@import "tailwindcss";" y dejar ":root, button, @media" src\index.css:

```
@import "tailwindcss";

:root {
  font-family: system-ui, Avenir, Helvetica, Arial, sans-serif;
  line-height: 1.5;
  font-weight: 400;

  color-scheme: light dark;
  color: rgba(255, 255, 255, 0.87);
  background-color: #242424;

  font-synthesis: none;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

button {
  border-radius: 8px;
  border: 1px solid transparent;
  padding: 0.6em 1.2em;
  font-size: 1em;
  font-weight: 500;
  font-family: inherit;
  background-color: #1a1a1a;
  cursor: pointer;
  transition: border-color 0.25s;
}
button:hover {
  border-color: #646cff;
}
button:focus,
button:focus-visible {
  outline: 4px auto -webkit-focus-ring-color;
}

@media (prefers-color-scheme: light) {
  :root {
    color: #213547;
    background-color: #ffffff;
  }
  a:hover {
    color: #747bff;
  }
  button {
    background-color: #f9f9f9;
  }
}

```

3. hacer prueba, " src\App.tsx":

```
 return (
    <>
      <div>
        <h1 className="text-3xl font-bold underline bg-amber-100">
          Hello world!
        </h1>
      </div>
     </>
 )
```
