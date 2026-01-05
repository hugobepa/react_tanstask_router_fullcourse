0. añadir validator a campo , "src\lib\RegisterForm.tsx":

```
<form.Field
          name="firstName"
          validators={{
            onBlur: ({ value }) => {
              if (value !== "John") {
                return "Your name must be John.";
              }
            },
            onChange: ({ value }) => {
              if (value.length < 2) {
                return "First name must be at least 2 characters";
              }
            },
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
                    {field.state.meta.errors.join(", ")}
                  </div>
                )}
              </div>
            );
          }}

```

1. modificar botton submit , "src\lib\RegisterForm.tsx":

```
 <form.Subscribe selector={(state) => state.canSubmit}>
          {(canSubmit) => (
            <button
              disabled={!canSubmit}
              className="bg-yellow-500 text-black p-2 mt-4 disabled:opacity-40 disabled:cursor-not-allowed"
              type="submit"
            >
              Submit
            </button>
          )}
        </form.Subscribe>
      </form>
```
