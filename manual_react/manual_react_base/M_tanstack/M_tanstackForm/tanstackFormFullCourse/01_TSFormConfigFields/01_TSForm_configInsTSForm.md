https://tanstack.com/form/latest/docs/installation
https://github.com/alialaa/tanstack-form-course/blob/first-form/src/lib/RegisterForm.tsx

0. terminal: npm i @tanstack/react-form
   npm i @tanstack/react-devtools
   npm i @tanstack/react-form-devtools
1. add devtools , "src\main.tsx":

```
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import "./index.css";
import App from "./App.tsx";
import { TanStackDevtools } from "@tanstack/react-devtools";
import { formDevtoolsPlugin } from "@tanstack/react-form-devtools";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <App />
    <TanStackDevtools plugins={[formDevtoolsPlugin()]} />
  </StrictMode>
);
```

2. crear interfaces y archivo, "src\lib\RegisterForm.tsx":

```
interface RegisterForm {
  firstName: string;
  lastName: string;
  age: number | undefined;
  email: string;
  password: string;
  confirmPassword: string;
  address: {
    street: string;
    city: string;
    state: string;
    zipCode: string;
  };
  skills: Array<{
    name: string;
    id: string;
    level: "beginner" | "intermediate" | "expert";
  }>;
  acceptTerms: boolean;
}
```

3. llamar archivo "src\App.tsx":

```
import "./App.css";
import RegisterForm from "./lib/RegisterForm";

function App() {
  return (
    <>
      <div className="flex min-h-svh flex-col items-center justify-center">
        <RegisterForm />
      </div>
    </>
  );
}
```

4. crear valores inciales, "src\lib\RegisterForm.tsx":

```
const defaultValues: RegisterForm = {
  firstName: "",
  lastName: "",
  age: undefined,
  email: "",
  password: "",
  confirmPassword: "",
  address: { street: "", city: "", state: "", zipCode: "" },
  skills: [],
  acceptTerms: false,
};

```

5. utilizar defaultValues en form, "src\lib\RegisterForm.tsx":

```
import { formOptions, useForm } from "@tanstack/react-form";

const formOpts = formOptions({
  defaultValues,
});

export default function RegisterForm() {
  const form = useForm({
    ...formOpts,
    onSubmit: (data) => {
      console.log({ data });
    },
  });
  return (
    <div>
      <h1>RegisterForm</h1>
      <form
        onSubmit={(e) => {
          e.preventDefault();
          form.handleSubmit();
        }}
      >
        <form.Field name="firstName">
          {(field) => {
            return <></>;
          }}
        </form.Field>
        <button type="submit">Submit</button>
      </form>
    </div>
  );
```

0. trabajar con informacion del proceso "useStore":

```
import { formOptions, useForm, useStore } from "@tanstack/react-form";

const firstName = useStore(form.store, (state) => state.values.firstName);
const isDirty = useStore(form.store, (state) => state.isDirty);
  return (

      <p>{firstName}</p>
    <p>{isDirty ? "dirty" : "pristine"}</p>
```

6. configurar "form.field", "src\lib\RegisterForm.tsx":

```
<form.Field name="firstName">
          {(field) => {
            return (
              <div className="mb-4">
                <input
                  type="text"
                  placeholder="nombre"
                  className="bg-black text-white border  border-white p-2 w-full"
                  value={field.state.value}
                  onChange={(e) => field.handleChange(e.target.value)}
                  onBlur={field.handleBlur}
                />
              </div>
            );
          }}
        </form.Field>
```

7. no aparece campo hasta rellenar primero , "src\lib\RegisterForm.tsx":

- "listeners={{ onChange:" para borrar los dos registros a la vez }}

```
  <form.Field
          name="firstName"
          listeners={{
             //onChangeDebounceMs: 500,
            onChange: ({ value }) => {
              if (!value) {
                form.setFieldValue("lastName", "");
              }
            },
          }}
        >



 <form.Subscribe selector={(state) => state.values.firstName}>
          {(firstName) => (
            <>
              {firstName && (
                <form.Field name="lastName">
                  {(field) => (
                    <div className="mb-4">
                      <input
                        className="bg-black text-white border border-white p-2 w-full"
                        placeholder="Last Name"
                        value={field.state.value}
                        onBlur={field.handleBlur}
                        onChange={(e) => field.handleChange(e.target.value)}
                      />
                    </div>
                  )}
                </form.Field>
              )}
            </>
          )}
        </form.Subscribe>
```

8. campo checkbox , "src\lib\RegisterForm.tsx":

```
 <form.Field name="acceptTerms">
          {(field) => {
            return (
              <div className="mb-4 mt-4">
                <label className="flex items-center gap-2">
                  <input
                    className="bg-black text-white border border-white p-2"
                    type="checkbox"
                    checked={field.state.value}
                    onBlur={field.handleBlur}
                    onChange={(e) => field.handleChange(e.target.checked)}
                  />
                  Accept Terms
                </label>
              </div>
            );
          }}
        </form.Field>
```
