https://zod.dev/

0. instalar terminal: npm i zod
1. importar en archivo " src\lib\RegisterForm.tsx ": `import * as z from "zod";`

2. crear esquema validacion formulario," src\lib\RegisterForm.tsx ":

```
import * as z from "zod";
const formSchema = z.object({
  firstName: z
    .string()
    .min(2, "First name should be at least 2 characters.")
    .max(50),
  lastName: z
    .string()
    .min(2, "Last name should be at least 2 characters.")
    .max(50),
  age: z
    .number()
    .min(18, "You must be at least 18 years old.")
    .max(120, "Age must be less than 120.")
    .optional(),
  acceptTerms: z.boolean().refine((val) => val === true, {
    message: "You must accept the terms and conditions.",
  }),
  email: z.email("Invalid email address.").optional(),
  password: z.string().min(6, "Password should be at least 6 characters."),
  confirmPassword: z.string(),
  address: z.object({
    street: z.string().min(5, "Street should be at least 5 characters."),
    city: z.string().min(2, "City should be at least 2 characters.").optional(),
    state: z
      .string()
      .min(2, "State should be at least 2 characters.")
      .optional(),
    zipCode: z
      .string()
      .min(5, "Zip Code should be at least 5 characters.")
      .optional(),
  }),
  skills: z.array(
    z.object({
      name: z.string(),
      id: z.string(),
      level: z.enum(["beginner", "intermediate", "expert"]),
    })
  ),
});


-igual que antes en el  interior de la const solo cambiar ": RegisterForm" por ": z.infer<typeof formSchema>"
-eliminar interface RegisterForm
const defaultValues: z.infer<typeof formSchema> = {
 ...
};


```

3. poner validators en RegisterForm, " src\lib\RegisterForm.tsx ":

```
export default function RegisterForm() {
  ....
    validators: {
      onChange: formSchema,
    },
    validationLogic: revalidateLogic({
      mode: "submit",
      modeAfterSubmission: "blur",
    }),
  ...
  });
```

4. poner texto alarma an cada campo " src\lib\RegisterForm.tsx ":

```
input:

<form.Field
          name="firstName"
          ....
          >
          {(field) => {
            return (
              <div className="mb-4">

                <input
                 ...
                />
                //!field.state.meta.isValid && field.state.meta.isDirty &&
                {!field.state.meta.isValid && (
                  <div className="text-red-500 mt-2" role="alert">
                    {field.state.meta.errors
                      .map((error) => error?.message)
                      .join(", ")}
                  </div>
                )}
campo select:

  {(subField) => (
                          <>
                            <select
                           ...
                            >
                             .....
                            </select>
                            {!field.state.meta.isValid && (
                              <div className="text-red-500 mt-2" role="alert">
                                {field.state.meta.errors
                                  .map((error) => error?.message)
                                  .join(", ")}
                              </div>
                            )}
                          </>


labeL:

   <form.Field name="acceptTerms">
          {(field) => {
            return (
              <div className="mb-4 mt-4">
                <label className="flex items-center gap-2">
                  <input
                   ...
                    onChange={(e) => field.handleChange(e.target.checked)}
                  />
                  Accept Terms
                </label>
              </div>
            );
          }}
        </form.Field>
```
