https://es.react.dev/reference/react/lazy
https://es.react.dev/reference/react/Suspense

1. Lazy Loading Form Components: https://github.com/alialaa/tanstack-form-course/tree/lazy-loading

src/hooks/form.tsx:

- { lazy } from "react";

```
import { createFormHook } from "@tanstack/react-form";
import { fieldContext, formContext } from "./form-context";
import { lazy } from "react";

const TextInput = lazy(() => import("@/components/form/TextInput.tsx"));
const Select = lazy(() => import("@/components/form/Select.tsx"));
const Checkbox = lazy(() => import("@/components/form/Checkbox.tsx"));
const SubmitButton = lazy(() => import("@/components/form/SubmitButton.tsx"));

export const { useAppForm, withForm, withFieldGroup } = createFormHook({
  fieldContext: fieldContext,
  formContext: formContext,
  fieldComponents: {
    TextInput: TextInput,
    Select: Select,
    Checkbox: Checkbox,
  },
  formComponents: {
    SubmitButton: SubmitButton,
  },
});

```

src/App.tsx:

```
import { Suspense } from "react";
import RegisterForm from "./lib/register-form/RegisterForm";

function App() {
  return (
    <>
      <Suspense fallback={<p>Loading...</p>}>
        <RegisterForm />
      </Suspense>
    </>
  );
}

export default App;
```

2. Breaking Forms into Smaller Pieces with withForm HOC: https://github.com/alialaa/tanstack-form-course/tree/withForm

src/lib/register-form/shared.ts:

```
import { formOptions } from "@tanstack/react-form";
import * as z from "zod";

export const registerFormSchema = z
  .object({
    firstName: z
      .string()
      .min(2, "First name should be at least 2 characters.")
      .max(50),
    ...
  })
  .refine((data) => data.password === data.confirmPassword, {
    error: "Passwords do not match",
    path: ["confirmPassword"],
  });
export const defaultValues: z.infer<typeof registerFormSchema> = {
  firstName: "",
 ...
  skills: [
    {
      name: "HTML",
      id: crypto.randomUUID(),
      level: "beginner",
    },
   ...
  ],
  acceptTerms: false,
};

export const registerFormOpts = formOptions({
  defaultValues,
});
```

0. "src/hooks/form.tsx":

```
import { createFormHook } from "@tanstack/react-form";
export const { useAppForm, withForm, withFieldGroup } = createFormHook
```

src/lib/register-form/RegisterSkills.tsx:

```
import { withForm } from "@/hooks/form";
import { registerFormOpts } from "./shared";
import {
  FieldDescription,
  FieldGroup,
  FieldLegend,
  FieldSet,
} from "@/components/ui/field";
import { Button } from "@/components/ui/button";

export const RegisterSkills = withForm({
  ...registerFormOpts,
  render: ({ form }) => {
    return (
      <form.AppField name="skills" mode="array">
        {(field) => {
          return (
            <FieldSet>
              <FieldLegend>Skills</FieldLegend>
              <FieldDescription>Your skills and expertise.</FieldDescription>
              <FieldGroup>
                {field.state.value.map((skill, index) => {
                  return (
                    <div key={skill.id} className="p-4 bg-gray-900 rounded">
                      <p className="mb-4 font-bold">{skill.name}</p>
                      <form.AppField
                        key={index}
                        name={`skills[${index}].level`}
                      >
                        {(subField) => {
                          return (
                            <subField.Select
                              label="Skill Level"
                              id={`skills-${index}-level`}
                            />
                          );
                        }}
                      </form.AppField>
                      <Button
                        className="mt-2"
                        variant="destructive"
                        type="button"
                        onClick={() => field.removeValue(index)}
                      >
                        Remove
                      </Button>
                    </div>
                  );
                })}
                <Button
                  onClick={() =>
                    field.pushValue({
                      name: `New Skill ${field.state.value.length + 1}`,
                      id: crypto.randomUUID(),
                      level: "beginner",
                    })
                  }
                  variant="secondary"
                  type="button"
                >
                  Add Skill
                </Button>
              </FieldGroup>
            </FieldSet>
          );
        }}
      </form.AppField>
    );
  },
});
```

src/lib/register-form/RegisterForm.tsx:

```

import {FieldGroup,} from "@/components/ui/field";
import { revalidateLogic } from "@tanstack/react-form";
import { registerFormOpts, registerFormSchema } from "./shared";
import { useAppForm } from "@/hooks/form";
import { RegisterSkills } from "./RegisterSkills";

export default function RegisterForm() {
  const form = useAppForm({
    ...registerFormOpts,
    onSubmit: ({ value, meta }) => {
      console.log(value);
      console.log(registerFormSchema.parse(value));
      console.log(meta);
    },
    ....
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
          ....

            <RegisterSkills form={form} />

            <form.AppField name="acceptTerms">
              {(field) => {
                return <field.Checkbox id="acceptTerms" label="Accept Terms" />;
              }}
            </form.AppField>
          </FieldGroup>

          <form.SubmitButton />
        </form>
      </form.AppForm>
    </div>
  );
}
```
