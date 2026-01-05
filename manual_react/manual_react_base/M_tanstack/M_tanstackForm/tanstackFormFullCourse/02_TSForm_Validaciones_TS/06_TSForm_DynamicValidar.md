0. validators dinamicos de campos , "src\lib\RegisterForm.tsx":

```
 <form.Field
          name="firstName"
          validators={{
            onDynamic: ({ value }) => {
              if (value.length < 2) {
                return "First name must be at least 2 characters";
              }
            },
          }}
          ...
        >
```

```
import { formOptions, revalidateLogic, useForm, useStore } from "@tanstack/react-form";

export default function RegisterForm() {
  ...
    validationLogic: revalidateLogic({
      mode: "submit",
      modeAfterSubmission: "blur",
    }),
    ...
  });

```
