https://zod.dev/

0. instalar terminal: npm i zod
1. importar en archivo " src\lib\RegisterForm.tsx ": `import * as z from "zod";`
2. poner validador en campo " src\lib\RegisterForm.tsx ":

```
<form.Field
          name="firstName"

          validators={{
            onBlur: z
              .string()
              .refine((val) => val !== "John", {
                error: "First name cannot be John",
              }),
            onChange: z
              .string()
              .min(2, "First name should be a least 2 characters").max(50),
          }}
          ....
          >
          {(field) => {
            return (
              <div className="mb-4">

                <input
                 ...
                />
                {!field.state.meta.isValid && (
                  <div className="text-red-500 mt-2" role="alert">
                    {field.state.meta.errors
                      .map((error) => error?.message)
                      .join(", ")}
                  </div>
                )}
```
