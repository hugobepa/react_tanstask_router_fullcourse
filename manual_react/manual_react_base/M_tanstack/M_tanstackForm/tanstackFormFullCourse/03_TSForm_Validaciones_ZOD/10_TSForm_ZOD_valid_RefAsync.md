https://zod.dev/

0. instalar terminal: npm i zod
1. importar en archivo " src\lib\RegisterForm.tsx ": `import * as z from "zod";`

# refine

2. añadir ").refine(...)"," src\lib\RegisterForm.tsx ":

```
import * as z from "zod";
const formSchema = z.object({
  ...igual que antes
}).refine((data) => data.password === data.confirmPassword, {
    error: "Passwords do not match",
    path: ["confirmPassword"],
  });

```

# async

0. " src\lib\RegisterForm.tsx ":
   - add "validationLogic" on RegisterForm
   - change "validators" -> onchange x onDynamic

```

import {revalidateLogic} from "@tanstack/react-form";
export default function RegisterForm() {
    ....
      validators: {
      onDynamic: formSchema,
      },
    validationLogic: revalidateLogic({
      mode: "submit",
      modeAfterSubmission: "blur",
    }),
    ....
  });
```

1. poner validator asyn en field " src\lib\RegisterForm.tsx ":

```
 <form.Field
          name="firstName"

          validators={{
            onChangeAsyncDebounceMs: 500,
            onChangeAsync: z.string().refine(
              async (value) => {
                await new Promise((r) => setTimeout(r, 1000));
                return value !== "John";
              },
              {
                error: "First name cannot be John (async check).",
              }
            ),
          }}
        ....
        >
```
