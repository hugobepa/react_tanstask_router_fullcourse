Creating Reusable Group of Fields with withFieldGroup HOC: https://github.com/alialaa/tanstack-form-course/tree/withFieldGroup

src/hooks/form.tsx:

```
import { createFormHook } from "@tanstack/react-form";

export const { useAppForm, withForm, withFieldGroup } = createFormHook(
```

src/components/form/PasswordFields.tsx:

```
import { withFieldGroup } from "@/hooks/form";
import * as z from "zod";

export const passwordsSchema = z
  .object({
    password: z.string().min(6, "Password should be at least 6 characters."),
    confirmPassword: z.string(),
  })
  .refine((data) => data.password === data.confirmPassword, {
    message: "Passwords do not match",
    path: ["confirmPassword"], // Optional: specifies where the error should appear
  });

const defaultValues: z.infer<typeof passwordsSchema> = {
  password: "",
  confirmPassword: "",
};

export const PasswordFields = withFieldGroup({
  defaultValues,
  render: function Render({ group }) {
    return (
      <>
        <group.AppField name="password">
          {(field) => {
            return (
              <field.TextInput
                label="Password"
                id="password"
                type="password"
                description="Your password (must be at least 8 characters long)"
              />
            );
          }}
        </group.AppField>

        <group.AppField name="confirmPassword">
          {(field) => {
            return (
              <field.TextInput
                label="Confirm Password"
                id="confirmPassword"
                type="password"
                description="Confirm your password."
              />
            );
          }}
        </group.AppField>
      </>
    );
  },
});
```

src/lib/register-form/shared.ts:

```
import { passwordsSchema } from "@/components/form/PasswordFields";
import { formOptions } from "@tanstack/react-form";
import * as z from "zod";

export const registerFormSchema = z
  .object({
    ... (sin cambios)
    email: z.email("Invalid email address.").optional(),
    // password: z.string().min(6, "Password should be at least 6 characters."),
    // confirmPassword: z.string(),
    ... (sincambios)
    ),
  })
  .and(passwordsSchema);
// .refine((data) => data.password === data.confirmPassword, {
//   error: "Passwords do not match",
//   path: ["confirmPassword"],
// });
export const defaultValues: z.infer<typeof registerFormSchema> = {
  firstName: "",
  ... (sin cambios)
  acceptTerms: false,
};

export const registerFormOpts = formOptions({
  defaultValues,
});
```

src/lib/register-form/RegisterForm.tsx:

```

import {FieldGroup} from "@/components/ui/field";
import { revalidateLogic } from "@tanstack/react-form";
import { registerFormOpts, registerFormSchema } from "./shared";
import { useAppForm } from "@/hooks/form";
import { PasswordFields } from "@/components/form/PasswordFields";

export default function RegisterForm() {
  const form = useAppForm({
    ...registerFormOpts,
    onSubmit: ({ value, meta }) => {
      console.log(value);
      console.log(registerFormSchema.parse(value));
      console.log(meta);
    },
   ...
  });

  return (
    <div className="text-start max-w-100 p-4">
      {/* {JSON.stringify(errors)} */}
      <form.AppForm>
        <form
          onSubmit={(e) => {
            e.preventDefault();
            form.handleSubmit({ key: "value" });
          }}
        >
          <FieldGroup>
            ...

            <PasswordFields
              form={form}
              fields={{
                password: "password",
                confirmPassword: "confirmPassword",
              }}
            />

           ...
          </FieldGroup>

          <form.SubmitButton />
        </form>
      </form.AppForm>
    </div>
  );
}
```
