https://tanstack.com/form/v1/docs/installation
https://tanstack.com/form/v1/docs/framework/react/quick-start
https://www.youtube.com/watch?v=6Tfk6iZgYP4
https://github.com/dmalvia/Nextjs_Tanstack_Form_Tutorial/blob/main/src/components/Form.tsx
14:20

[/* eslint-disable-next-line */]: #

0. instalar,terminal: npm i @tanstack/react-form

1. creamos las etiquetas, "src\components\Form.tsx":

```
import { useForm } from "@tanstack/react-form";


export const Form = () => {
  const form = useForm({
    defaultValues: {
      fullname: "",
      email: "",
      password: "",
      confirmPassword: "",
    },
  });

```

2. crear los campos, "src\components\Form.tsx":

```
return :(

  <form action="" className="bg-gray-500/50 flex-col-1">
      //tipo 1:

    <form.Field
          name="fullname"
          validators={{
            onChange: ({ value }) =>
              !value
                ? "Fullname is required"
                : value.length < 3
                ? "Fullname must be at least 3 characters"
                : undefined,
          }}
          /* eslint-disable-next-line */
          children={(field) => (
            <div>
              <label htmlFor={field.name}>Fullname</label>
              <input
                name={field.name}
                placeholder="fullname"
                value={field.state.value}
                onBlur={field.handleBlur}
                onChange={(e) => field.handleChange(e.target.value)}
              />

          )}
        />

        tipo 2:

        <form.Field name="email">
          {(field) => (
            <div>
              <label htmlFor={field.name}>Email</label>
              <input
                name={field.name}
                placeholder="email"
                value={field.state.value}
                onBlur={field.handleBlur}
                onChange={(e) => field.handleChange(e.target.value)}
              />
            </div>
          )}
        </form.Field>
      <button type="submit">submit</button>

)
```

3. .configurar button y eventos basica,"src\components\Form.tsx":
   - e.preventDefault(); para que no se actulize con click
   - handleSubmit() llamar funcion extraer datos

```
export const Form = () => {
  ...
    onSubmit: async ({ value }) => {
      console.log("valores form", value);
    },
  });

  return (

  <form
        onSubmit={(e) => {
          e.preventDefault();
          form.handleSubmit();
        }}
      >
```

4. Validacion a nivel de campo .validators + errorsMessage, "src\components\Form.tsx":

```
<form.Field
          name="fullname"
          validators={{
            onChange: ({ value }) =>
              !value
                ? "fullname is required"
                : value.length < 3
                ? "fullname must be at least 3 characters"
                : undefined,
          }}
            ....
            {field.state.meta.errors ? (
                <em role="alert">{field.state.meta.errors}</em>
              ) : null}
            </div>
          )}
        />
```

5. validaciona a nivel de formulario, "src\components\Form.tsx":

```
import { useForm, useStore } from "@tanstack/react-form";

const form = useForm({
    ...
    validators: {
      onChange: ({ value }) => {
        if (!/\S+@\S+\.\S+/.test(value.email)) {
          return "Email address not valid";
        }
      },
    },
    onSubmit: async
   ....
    });

const formErrorMap = useStore(form.store, (state) => state.errorMap);

  return (

    <form.Field name="email">
              ...
              {formErrorMap.onChange ? (
                <em role="alert">{formErrorMap.onChange}</em>
              ) : null}
            </div>
          )}
        </form.Field>

```

6.  validaciona entre campos ejemplo password y confirmPassword, "src\components\Form.tsx":
    - para leer valor otro campo(onChangeListenTo:,fieldApi.form.getFieldValue("password")):
      onChangeListenTo: ["password"],
      onChange: ({ value, fieldApi }) => {
      if (value !== fieldApi.form.getFieldValue("password"))

```
 <form.Field
          name="confirmPassword"
          validators={{
            onChangeListenTo: ["password"],
            onChange: ({ value, fieldApi }) => {
              if (value !== fieldApi.form.getFieldValue("password")) {
                return "Passwords do not match";
              }
              return undefined;
            },
          }}
        >
 {(field) => (
            <div>
            ...
              {field.state.meta.errors ? (
                <em role="alert">{field.state.meta.errors}</em>
              ) : null}
            </div>
          )}
        </form.Field>
```

7. configurar accion para enviar formulario servidor, "src\app\actions.ts":

```
"use server";
/* eslint-disable-next-line */
const submitForm = async (value: {}) => {
  console.log("Form submitted: ", value);
  return { success: true, message: "Form submitted successfully" };
};

export default submitForm;
```

8. utilizar acciond e enviar , "src\components\Form.tsx":

```
import submitForm from "@/app/actions";
import React, { useState } from "react";

export const Form = () => {
  const [response, setResponse] = useState<string | null>(null);
   const form = useForm({
    ...
    onSubmit: async ({ value }) => {
      //Do somethig here
      console.log("Form Values are : ", value);

      const result = await submitForm(value);
      setResponse(result.message);

      if (result.success) {
        form.reset();
      }
    },
  });


return(
  <button type="submit">Submit</button>
        {response && <p>{response}</p>}
      </form>
    </div>

```
