**Model** contains the business logic of the application, which includes data validation and trimming. The **Model** validates the request parameters through **Schema**, and use it to make calls to the **Store**. 

The idea behind the **Model** is:

- contains orchestration of business logic (chaining, transactions etc)
- handles request/response schema validation
- pure functions and testable
- the single entry for data-validation - all validations should be performed here, rather than scattered across the modules

```javascript
export default function Model ({ store, schema }) {
  async function one (id) {
    return store.one(id)
  }

  async function all () {
    return store.all()
  }

  async function create ({ id, name }) {
    // Make params explicit
    const params = { id, name }

    // Perform validation of request schema here
    const validatedParams = await schema('food', params)

    // Call store with the validated params
    return store.create(validatedParams)
  }

  return {
    one,
    all,
    create
  }
}
```