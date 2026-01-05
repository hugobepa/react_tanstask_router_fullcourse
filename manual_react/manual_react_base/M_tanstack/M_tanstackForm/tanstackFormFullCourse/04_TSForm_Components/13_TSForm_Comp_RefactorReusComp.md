1. refactorizacion: https://github.com/alialaa/tanstack-form-course/tree/useAppForm-1
   hooks:

src/hooks/form-context.tsx :

```
import { createFormHookContexts } from "@tanstack/react-form";

export const { fieldContext, formContext, useFieldContext, useFormContext } =
  createFormHookContexts();
```

src/hooks/form.tsx:

```
import { createFormHook } from "@tanstack/react-form";
import { fieldContext, formContext } from "./form-context";

export const { useAppForm, withForm, withFieldGroup } = createFormHook({
  fieldContext: fieldContext,
  formContext: formContext,
  fieldComponents: {},
  formComponents: {},
});
```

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
      city: z
        .string()
        .min(2, "City should be at least 2 characters.")
        .optional(),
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
  })
  .refine((data) => data.password === data.confirmPassword, {
    error: "Passwords do not match",
    path: ["confirmPassword"],
  });
export const defaultValues: z.infer<typeof registerFormSchema> = {
  firstName: "",
  lastName: "",
  age: undefined,
  // email: "",
  password: "",
  confirmPassword: "",
  address: { street: "" },
  skills: [
    {
      name: "HTML",
      id: crypto.randomUUID(),
      level: "beginner",
    },
    {
      name: "CSS",
      id: crypto.randomUUID(),
      level: "beginner",
    },
    {
      name: "JavaScript",
      id: crypto.randomUUID(),
      level: "beginner",
    },
  ],
  acceptTerms: false,
};

export const registerFormOpts = formOptions({
  defaultValues,
});
```

src/lib/register-form/RegisterForm.tsx:

```
import { registerFormOpts, registerFormSchema } from "./shared";
import { useAppForm } from "@/hooks/form";

export default function RegisterForm() {
  const form = useAppForm({
    ...registerFormOpts,
    onSubmit: ({ value, meta }) => {
      console.log(value);
      console.log(registerFormSchema.parse(value));
      console.log(meta);
    },
    validators: {
      onDynamic: registerFormSchema,
    },
    validationLogic: revalidateLogic({
      mode: "submit",
      modeAfterSubmission: "blur",
    }),
  });
```

2. Creating Reusable Field Components : https://github.com/alialaa/tanstack-form-course/tree/useAppForm-3

todo lo del "src/components/ui/..." viene directamnete de shadcn

src/components/form/Checkbox.tsx:

```
import { useFieldContext } from "@/hooks/form-context";
import { Field, FieldContent, FieldError, FieldLabel } from "../ui/field";

import { Checkbox } from "../ui/checkbox";

export default function CustomCheckbox({
  label,
  id,
}: {
  label: string;
  id: string;
}) {
  const field = useFieldContext<boolean>();
  return (
    <Field>
      <div className="flex items-center gap-2">
        <Checkbox
          id={id}
          checked={field.state.value}
          onCheckedChange={(checked) => field.handleChange(checked === true)}
          onBlur={field.handleBlur}
        />
        <FieldContent>
          <FieldLabel htmlFor={id}>{label}</FieldLabel>
        </FieldContent>
      </div>
      {!field.state.meta.isValid && (
        <FieldError>
          {field.state.meta.errors.map((error) => error?.message).join(", ")}
        </FieldError>
      )}
    </Field>
  );
}
```

src/components/form/Select.tsx:

```
import { useFieldContext } from "@/hooks/form-context";
import { Field, FieldDescription, FieldError, FieldLabel } from "../ui/field";
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select";

export default function Dropdown({
  label,
  id,
  description,
}: {
  label: string;
  id: string;
  description?: string;
}) {
  const field = useFieldContext<string>();
  return (
    <Field>
      <FieldLabel htmlFor={id}>{label}</FieldLabel>
      <Select
        value={field.state.value}
        onValueChange={(value) => field.handleChange(value as any)}
      >
        <SelectTrigger id={id} onBlur={field.handleBlur}>
          <SelectValue placeholder={label} />
        </SelectTrigger>
        <SelectContent>
          <SelectItem value="beginner">Beginner</SelectItem>
          <SelectItem value="intermediate">Intermediate</SelectItem>
          <SelectItem value="expert">Expert</SelectItem>
        </SelectContent>
      </Select>

      {description && <FieldDescription>{description}</FieldDescription>}
      {!field.state.meta.isValid && (
        <FieldError>
          {field.state.meta.errors.map((error) => error?.message).join(", ")}
        </FieldError>
      )}
    </Field>
  );
}
```

src/components/form/TextInput.tsx:

```
import {
  Field,
  FieldDescription,
  FieldError,
  FieldLabel,
} from "@/components/ui/field";
import { Input } from "../ui/input";
import { useFieldContext } from "@/hooks/form-context";

export default function TextInput({
  label,
  description,
  id,
  type = "text",
}: {
  label: string;
  id: string;
  description?: string;
  type?: string;
}) {
  const field = useFieldContext<string>();
  return (
    <Field>
      <FieldLabel htmlFor={id}>{label}</FieldLabel>
      <Input
        id={id}
        type={type}
        placeholder={label}
        value={field.state.value}
        onBlur={field.handleBlur}
        onChange={(e) => field.handleChange(e.target.value)}
      />
      {description && <FieldDescription>{description}</FieldDescription>}
      {!field.state.meta.isValid && (
        <FieldError>
          {field.state.meta.errors.map((error) => error?.message).join(", ")}
        </FieldError>
      )}
    </Field>
  );
}
```

src/hooks/form.tsx:

```
import { createFormHook } from "@tanstack/react-form";
import { fieldContext, formContext } from "./form-context";
import TextInput from "@/components/form/TextInput";
import Select from "@/components/form/Select.tsx";
import Checkbox from "@/components/form/Checkbox.tsx";

export const { useAppForm, withForm, withFieldGroup } = createFormHook({
  fieldContext: fieldContext,
  formContext: formContext,
  fieldComponents: {
    TextInput: TextInput,
    Select: Select,
    Checkbox: Checkbox,
  },
  formComponents: {},
});
```

src/lib/register-form/RegisterForm.tsx:

```
import { Button } from "@/components/ui/button";
import {
 FieldDescription,
 FieldGroup,
 FieldLegend,
 FieldSet,
} from "@/components/ui/field";
import { revalidateLogic } from "@tanstack/react-form";
import { registerFormOpts, registerFormSchema } from "./shared";
import { useAppForm } from "@/hooks/form";

export default function RegisterForm() {
 const form = useAppForm({
   ...registerFormOpts,
   onSubmit: ({ value, meta }) => {
     console.log(value);
     console.log(registerFormSchema.parse(value));
     console.log(meta);
   },
   validators: {
     onDynamic: registerFormSchema,
   },
   validationLogic: revalidateLogic({
     mode: "submit",
     modeAfterSubmission: "blur",
   }),
 });

 return (
   <div className="text-start max-w-100 p-4">
     {/* {JSON.stringify(errors)} */}
     <form
       onSubmit={(e) => {
         e.preventDefault();
         form.handleSubmit({ key: "value" });
       }}
     >
       <FieldGroup>
         <form.AppField name="firstName">
           {(field) => {
             return (
               <field.TextInput
                 id="firstName"
                 label="First Name"
                 description="Your First Name"
               />
             );
           }}
         </form.AppField>

         <form.AppField name="password">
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
         </form.AppField>


         <form.AppField name="skills" mode="array">
           {(field) => {
             return (
               <FieldSet>
                 <FieldLegend>Skills</FieldLegend>
                 <FieldDescription>
                   Your skills and expertise.
                 </FieldDescription>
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
         <form.AppField name="acceptTerms">
           {(field) => {
             return <field.Checkbox id="acceptTerms" label="Accept Terms" />;
           }}
         </form.AppField>
         <form.Subscribe selector={(state) => state.canSubmit}>
           {(canSubmit) => (
             <div>
               <Button
                 disabled={!canSubmit}
                 type="submit"
                 onClick={() => form.handleSubmit({ submitAction: "save" })}
               >
                 Save
               </Button>
               <Button
                 disabled={!canSubmit}
                 type="submit"
                 onClick={() => form.handleSubmit({ submitAction: "goback" })}
               >
                 Save & Go back
               </Button>
             </div>
           )}
         </form.Subscribe>
       </FieldGroup>
     </form>
   </div>
 );
}
```

3. Creating Reusable Form Components: https://github.com/alialaa/tanstack-form-course/tree/useAppForm-4

src/components/form/SubmitButton.tsx`:

```
import { useFormContext } from "@/hooks/form-context";
import { Button } from "../ui/button";

export default function SubmitButton() {
  const form = useFormContext();
  return (
    <form.Subscribe selector={(state) => state.canSubmit}>
      {(canSubmit) => (
        <div>
          <Button
            disabled={!canSubmit}
            type="submit"
            onClick={() => form.handleSubmit({ submitAction: "save" })}
          >
            Save
          </Button>
          <Button
            disabled={!canSubmit}
            type="submit"
            onClick={() => form.handleSubmit({ submitAction: "goback" })}
          >
            Save & Go back
          </Button>
        </div>
      )}
    </form.Subscribe>
  );
}
```

src/hooks/form.tsx;
-importar submitButton

```
import { createFormHook } from "@tanstack/react-form";
import { fieldContext, formContext } from "./form-context";
import TextInput from "@/components/form/TextInput";
import Select from "@/components/form/Select.tsx";
import Checkbox from "@/components/form/Checkbox.tsx";
import SubmitButton from "@/components/form/SubmitButton";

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

src/lib/register-form/RegisterForm.tsx:

- add <form.SubmitButton />

```

import { revalidateLogic } from "@tanstack/react-form";
import { registerFormOpts, registerFormSchema } from "./shared";
import { useAppForm } from "@/hooks/form";

export default function RegisterForm() {
  const form = useAppForm({
    ...registerFormOpts,
    onSubmit: ({ value, meta }) => {
      console.log(value);
      console.log(registerFormSchema.parse(value));
      console.log(meta);
    },
    validators: {
      onDynamic: registerFormSchema,
    },
    validationLogic: revalidateLogic({
      mode: "submit",
      modeAfterSubmission: "blur",
    }),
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

         </FieldGroup>
          <form.SubmitButton />
        </form>
      </form.AppForm>
    </div>
  );
}
```
