"src\App.tsx":

- add Link

```
 component: () => (
    <div className="bg-blue-500 p-2">
      <h1 className="text-2xl font-bold">Root Route</h1>
      <div className="p-2 flex gap-2 mb-4 bg-teal-600">
        <Link to="/" className="[&.active]:font-bold">
          Home
        </Link>
        <Link to='/about'>About</Link>
      </div>
      <Outlet />
      <TanStackRouterDevtools position="top-right" />
    </div>
  ),
});

//para poder hacer llamar las rutas
declare module "@tanstack/react-router" {
  interface Register {
    router: typeof router;
  }
}
```
