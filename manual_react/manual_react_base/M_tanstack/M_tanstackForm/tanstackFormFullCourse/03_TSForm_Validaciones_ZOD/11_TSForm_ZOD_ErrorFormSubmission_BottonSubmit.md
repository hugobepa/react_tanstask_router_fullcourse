0. registerForm -- onSubmit," src\lib\RegisterForm.tsx ":

```
export default function RegisterForm() {
  const form = useForm({
    ...formOpts,
    onSubmit: ({ value, meta }) => {
      console.log(value);
      console.log(formSchema.parse(value)); //para ver skill despues trasnform()
      console.log(meta);
    },
    ...
 });
```

1. si tienes problemas change defaultValues," src\lib\RegisterForm.tsx ":
   -Email: en const formSchema = email esta como optional: z.email().optional(),
   -Address:Porque los campos estaban definidos pero no creados
   - comentar campo email
   - modificar campo address

```
const defaultValues: z.infer<typeof formSchema> = {
  ...
  //email:"",
  password: "",
  confirmPassword: "",
  address: { street: "" },
 ...
};

```

2. (opcional) add ".transform(...)" to "const formSchema = z"," src\lib\RegisterForm.tsx ":
   -para transformar datos de salida dee skills

```
const formSchema = z
  .object({
   ...
    ),
  })
  .transform((data)=>({...data,skills:data.skills.map((s)=>s.id)}))
  .refine((data) => data.password === data.confirmPassword, {
    error: "Passwords do not match",
    path: ["confirmPassword"],
  });
```

3. comentar listneener:

```
const form = useForm({
    ...formOpts,
    onSubmit: (data) => {
      console.log({ data });
    },

   ...
    // listeners: {
    //   onChange: ({ formApi, fieldApi }) => {
    //     console.log(formApi, fieldApi);
    //   },
    // },
  });
```

4. add "key:"value"" en form.handleSubmit(:

```
return (
    <div className="text-start max-w-100 p-4">

      <form
        onSubmit={(e) => {
          e.preventDefault();
          form.handleSubmit({ key: "value" });
        }}
      >
```

5. añadir boton " Save & Go back" and function (onClick=) en 2 botones:

```
   <form.Subscribe selector={(state) => state.canSubmit}>
          {(canSubmit) => (
            <div>
              <button
                disabled={!canSubmit}
                className="bg-yellow-500 text-black p-2 mt-4 disabled:opacity-40 disabled:cursor-not-allowed"
                type="submit"
                onClick={() => form.handleSubmit({ submitAction: "save" })}
              >
                Save
              </button>
              <button
                disabled={!canSubmit}
                className="bg-yellow-500 text-black p-2 mt-4 disabled:opacity-40 disabled:cursor-not-allowed"
                type="submit"
                onClick={() => form.handleSubmit({ submitAction: "goback" })}
              >
                Save & Go back
              </button>
            </div>
          )}
        </form.Subscribe>
      </form>
```

# z.coerce

z.coerce en Zod es una funcionalidad que convierte automáticamente un valor de un tipo a otro

import { z } from 'zod';

// Convierte una cadena a número
const schemaNum = z.coerce.number();
schemaNum.parse("123"); // Retorna 123 (número)
schemaNum.parse("abc"); // Lanza error

// Convierte a booleano
const schemaBool = z.coerce.boolean();
schemaBool.parse("true"); // Retorna true
schemaBool.parse("false"); // Retorna false
schemaBool.parse(""); // Retorna false (coerción de valores falsy)

// Con tipos específicos y límites
const schemaEdad = z.coerce.number().int().positive();
schemaEdad.parse("25"); // Retorna 25
schemaEdad.parse("0"); // Lanza error (no positivo)

// Para inputs, especificando el tipo de entrada
const schemaInput = z.coerce.number<string>().refine(n => n > 0, "Debe ser positivo");
schemaInput.parse("10"); // Retorna 10

# z.transform()

z.transform()
en Zod es un método para transformar el valor de un dato validado; es decir, aplica una función para cambiar el formato o tipo de un valor que ya ha pasado las validaciones del esquema base, como convertir una cadena de texto a un número usando z.string().transform(Number)

const EsquemaProducto = z.object({
nombre: z.string(),
// Convierte el string "precio" a un número (Number)
precio: z.string().transform(Number).optional(),
// Convierte el string "fecha" a un objeto Date
fechaCreacion: z.string().transform(val => new Date(val)),
});

// Datos de entrada (ej. de una API)
const datos = {
nombre: "Laptop",
precio: "999.99", // Es un string
fechaCreacion: "2024-01-15T10:00:00Z" // Es un string
};

const productoValidado = EsquemaProducto.parse(datos);

console.log(productoValidado);
// Salida: { nombre: 'Laptop', precio: 999.99, fechaCreacion: 2024-01-15T10:00:00Z }
// Nota: 'precio' es ahora un número y 'fechaCreacion' un objeto Date
console.log(typeof productoValidado.precio); // 'number'
