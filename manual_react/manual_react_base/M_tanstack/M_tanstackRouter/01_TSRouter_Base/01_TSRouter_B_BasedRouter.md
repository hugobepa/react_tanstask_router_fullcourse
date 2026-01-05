0. ejemplo sencillo de navegacion "src\main.tsx":

```
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import "./index.css";
//import App from "./App.tsx";
import {
  createRootRoute,
  createRoute,
  createRouter,
  RouterProvider,
  Outlet,
} from "@tanstack/react-router";
import { TanStackRouterDevtools } from "@tanstack/react-router-devtools";

//creacion de ruta raiz
//poner  <outlet/> para aceptar paginas desde la raiz
// TanStackRouterDevtools posicionar herramienta para trabajar
const rootRoute = createRootRoute({
  component: () => (
    <div className="bg-green-500 p-2">
      <h1 className="text-2xl font-bold">Root Route</h1>
      <Outlet />
      <TanStackRouterDevtools position="top-right" />
    </div>
  ),
});

//pagina home
const indexRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: "/",
  component: function Index() {
    return (
      <div className="p-2 bg-violet-500">
        <h3 className="text-xl font-bold">Home</h3>
      </div>
    );
  },
});

//pagina about
const aboutRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: "/about",
  component: function Index() {
    return (
      <div className="p-2 bg-pink-600">
        <h3 className="text-xl font-bold">About</h3>
      </div>
    );
  },
});

//agregar paginas a raiz
const routeTree = rootRoute.addChildren([indexRoute, aboutRoute]);
//crear ruta
const router = createRouter({ routeTree });

// <RouterProvider router={router} />   poder trabajar con ruta
createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <RouterProvider router={router} />
  </StrictMode>
);

```
