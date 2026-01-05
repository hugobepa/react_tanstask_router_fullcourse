0. validators desde el formulario , "src\lib\RegisterForm.tsx":

```
 const form = useForm({
    ....
    validators: {
      onChange: ({ value }) => {
        return {
          fields: {
            firstName: !value.firstName ? "First name is required" : undefined,
            "address.street": !value.address.street
              ? "Street is required"
              : undefined,
            "skills[0].level":
              value.skills[0]?.level !== "expert"
                ? "Your must be an expert"
                : undefined,
          },
        };
      },
    },
```

1. añadir avisos de error en los campos , "src\lib\RegisterForm.tsx":

```
campo sencillo:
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


campo compuesto 8aaray-select):
  </select>
                            {!subField.state.meta.isValid && (
                              <div className="text-red-500 mt-2" role="alert">
                                {subField.state.meta.errors.join(", ")}
                              </div>
                            )}
                          </>

```
